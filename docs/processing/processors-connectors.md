# Processors & Connectors for Profiling

The OpenTelemetry Collector provides several processors and connectors that support the profiling signal. This page documents all available components and their usage.

## Overview

```mermaid
graph LR
    A[Receivers] --> B[Processors]
    B --> C[Connectors]
    C --> D[Exporters]
    
    B --> B1[Transform]
    B --> B2[Filter]
    B --> B3[K8s Attributes]
    B --> B4[Resource Detection]
    B --> B5[Batch]
    
    C --> C1[signal2metric]
    C --> C2[Count]
    
    style A fill:#e3f2fd
    style B fill:#fff3e0
    style C fill:#f3e5f5
    style D fill:#e8f5e9
```

---

## Processors Supporting Profiles

### 1. Transform Processor ⭐

**Purpose:** Modify profiling data using OTTL expressions

**Status:** ✅ Production Ready  
**Profiling Support:** ✅ Full Support (since v0.100.0)

#### Configuration

```yaml
processors:
  transform/profiles:
    profile_statements:
      # Resource context
      - context: resource
        statements:
          - set(attributes["deployment.environment"], "production")
          - set(attributes["service.name"], Lower(attributes["service.name"]))
      
      # Scope context
      - context: scope
        statements:
          - set(attributes["profiler.type"], "ebpf")
      
      # Profile context
      - context: profile
        statements:
          - set(attributes["profile.type"], "cpu")
          - drop() where attributes["thread.name"] == "idle"
```

#### Supported Contexts

| Context | Operations | Use Case |
|---------|-----------|----------|
| `resource` | Set, delete, transform resource attributes | Service/host/K8s metadata |
| `scope` | Modify instrumentation scope | Profiler identification |
| `profile` | Modify profile and sample attributes | Profile-level transformations |

#### Common Use Cases

```yaml
# 1. Normalize naming
- set(attributes["service.name"], replace_pattern(attributes["service.name"], "-prod$", ""))

# 2. Add business context
- set(attributes["team"], "payments") where attributes["service.name"] == "payment-api"

# 3. Filter samples
- drop() where attributes["function.name"] starts with "runtime.gc"

# 4. Enrich with computed fields
- set(attributes["duration_ms"], (end_time_unix_nano - start_time_unix_nano) / 1000000)
```

**[Full OTTL documentation →](ottl-support.md)**

---

### 2. Filter Processor

**Purpose:** Include or exclude profiles based on conditions

**Status:** ✅ Production Ready  
**Profiling Support:** ✅ Full Support (since v0.105.0)

#### Configuration

```yaml
processors:
  filter/profiles:
    profiles:
      # Exclude profiles
      exclude:
        match_type: expr
        expressions:
          # Drop test namespaces
          - 'resource.attributes["k8s.namespace.name"] == "test"'
          
          # Drop empty profiles
          - 'len(samples) == 0'
          
          # Drop idle threads
          - 'attributes["thread.name"] == "idle"'
      
      # Or include only specific profiles
      include:
        match_type: expr
        expressions:
          # Only production profiles
          - 'resource.attributes["deployment.environment"] == "production"'
          
          # Only specific services
          - 'resource.attributes["service.name"] in ["api", "worker"]'
```

#### Match Types

| Type | Description | Example |
|------|-------------|---------|
| `expr` | OTTL expressions | `attributes["x"] > 10` |
| `strict` | Exact attribute match | `key: value` |
| `regexp` | Regex match | `value: "prod-.*"` |

#### Filtering Strategies

```yaml
# 1. By namespace
exclude:
  match_type: strict
  resource_attributes:
    - key: k8s.namespace.name
      value: kube-system

# 2. By service name pattern
exclude:
  match_type: regexp
  resource_attributes:
    - key: service.name
      value: "test-.*"

# 3. By profile duration
exclude:
  match_type: expr
  expressions:
    - '(profile.end_time_unix_nano - profile.start_time_unix_nano) < 1000000000'

# 4. By sample count
exclude:
  match_type: expr
  expressions:
    - 'count(samples) < 10'
```

---

### 3. Kubernetes Attributes Processor

**Purpose:** Enrich profiles with Kubernetes metadata

**Status:** ✅ Production Ready  
**Profiling Support:** ✅ Supported (since v0.110.0)

#### Configuration

```yaml
processors:
  k8sattributes:
    # Authentication
    auth_type: serviceAccount  # or kubeConfig
    
    # Passthrough (if false, fetch from K8s API)
    passthrough: false
    
    # What to extract
    extract:
      metadata:
        - k8s.namespace.name
        - k8s.pod.name
        - k8s.pod.uid
        - k8s.pod.start_time
        - k8s.deployment.name
        - k8s.replicaset.name
        - k8s.statefulset.name
        - k8s.daemonset.name
        - k8s.job.name
        - k8s.cronjob.name
        - k8s.node.name
        - k8s.cluster.name
      
      labels:
        - tag_name: app.label.component
          key: app.kubernetes.io/component
          from: pod
        - tag_name: app.label.version
          key: app.kubernetes.io/version
          from: pod
      
      annotations:
        - tag_name: team
          key: team
          from: namespace
    
    # Pod association (how to link profiles to pods)
    pod_association:
      - sources:
          - from: resource_attribute
            name: k8s.pod.ip
      - sources:
          - from: resource_attribute
            name: k8s.pod.uid
      - sources:
          - from: connection  # From network connection
```

#### Extracted Attributes

**Pod Metadata:**
```yaml
k8s.namespace.name: "production"
k8s.pod.name: "payment-api-7d8f9-xyz"
k8s.pod.uid: "abc123-456-789"
k8s.pod.start_time: "2024-01-15T10:30:00Z"
k8s.node.name: "worker-node-01"
```

**Owner Metadata:**
```yaml
k8s.deployment.name: "payment-api"
k8s.replicaset.name: "payment-api-7d8f9"
```

**Labels & Annotations:**
```yaml
app.label.component: "backend"
app.label.version: "v1.2.3"
team: "payments"
```

#### Best Practices

```yaml
# Recommended configuration
k8sattributes:
  auth_type: serviceAccount
  passthrough: false
  
  extract:
    metadata:
      - k8s.namespace.name    # Always useful
      - k8s.pod.name          # Pod identity
      - k8s.deployment.name   # Service grouping
      - k8s.node.name         # Node distribution
    
    labels:
      - tag_name: app
        key: app
        from: pod
      - tag_name: version
        key: version
        from: pod
  
  pod_association:
    - sources:
        - from: resource_attribute
          name: k8s.pod.ip
```

---

### 4. Resource Detection Processor

**Purpose:** Automatically detect and add resource attributes

**Status:** ✅ Production Ready  
**Profiling Support:** ✅ Supported

#### Configuration

```yaml
processors:
  resourcedetection:
    detectors: 
      - env        # Environment variables
      - system     # System info (hostname, OS)
      - docker     # Docker metadata
      - kubernetes # K8s metadata
      - gcp        # Google Cloud
      - aws        # Amazon Web Services
      - azure      # Microsoft Azure
    
    timeout: 5s
    override: false  # Don't override existing attributes
```

#### Detected Attributes by Detector

**`env` detector:**
```yaml
# From OTEL_RESOURCE_ATTRIBUTES env var
service.name: "my-service"
deployment.environment: "production"
```

**`system` detector:**
```yaml
host.name: "worker-node-01"
host.arch: "amd64"
os.type: "linux"
os.description: "Ubuntu 22.04"
```

**`kubernetes` detector:**
```yaml
k8s.cluster.name: "production-cluster"
k8s.node.name: "worker-01"
```

**`gcp` detector:**
```yaml
cloud.provider: "gcp"
cloud.platform: "gcp_kubernetes_engine"
cloud.region: "us-central1"
cloud.availability_zone: "us-central1-a"
gcp.gke.cluster.name: "my-cluster"
```

**`aws` detector:**
```yaml
cloud.provider: "aws"
cloud.platform: "aws_eks"
cloud.region: "us-east-1"
cloud.account.id: "123456789012"
```

---

### 5. Batch Processor

**Purpose:** Batch profiles for efficient transmission

**Status:** ✅ Production Ready  
**Profiling Support:** ✅ Supported

#### Configuration

```yaml
processors:
  batch:
    # Maximum time to wait before sending
    timeout: 10s
    
    # Send after this many profiles
    send_batch_size: 100
    
    # Maximum batch size (hard limit)
    send_batch_max_size: 1000
```

#### Sizing Guidelines

| Scenario | timeout | send_batch_size | Reasoning |
|----------|---------|-----------------|-----------|
| **High volume** | 5s | 200 | Quick batching, frequent sends |
| **Low volume** | 30s | 50 | Wait for more data |
| **Low latency** | 2s | 50 | Minimize delay |
| **High efficiency** | 20s | 500 | Larger batches |

#### Best Practices

```yaml
# Recommended starting point
batch:
  timeout: 10s
  send_batch_size: 100
  send_batch_max_size: 1000

# Tune based on:
# - Profile rate (samples/sec)
# - Network latency
# - Memory constraints
# - Required freshness
```

---

### 6. Memory Limiter Processor

**Purpose:** Prevent OOM by limiting memory usage

**Status:** ✅ Production Ready  
**Profiling Support:** ✅ Supported

#### Configuration

```yaml
processors:
  memory_limiter:
    check_interval: 1s
    limit_mib: 512      # Hard limit
    spike_limit_mib: 128  # Allow spikes up to this
```

---

## Connectors Supporting Profiles

### 1. signal2metric Connector ⭐⭐⭐

**Purpose:** Convert profiling data into metrics

**Status:** ✅ Production Ready  
**Profiling Support:** ✅ Full Support (since v0.115.0)

This is the **most powerful connector** for profiling! It extracts time-series metrics from profile samples.

#### Basic Configuration

```yaml
connectors:
  signaltometrics:
    profiles:
      # Metric 1: CPU time per function
      - name: cpu.time.by.function
        description: "CPU time consumed per function"
        unit: ns
        sum:
          value: value_double  # Sample value
          attributes:
            - key: attributes["function.name"]
            - key: attributes["thread.name"]
            - key: resource.attributes["service.name"]
      
      # Metric 2: Profile sample count
      - name: profile.samples.count
        description: "Number of profile samples"
        sum:
          value: "1"  # Count each sample
          attributes:
            - key: resource.attributes["service.name"]
            - key: resource.attributes["k8s.namespace.name"]
```

#### Metric Types

**1. Sum (Cumulative)**
```yaml
- name: cpu.time.total
  unit: ns
  sum:
    value: value_double
    attributes:
      - key: attributes["function.name"]
```

**2. Gauge (Instantaneous)**
```yaml
- name: memory.current
  unit: bytes
  gauge:
    value: Double(attributes["alloc.size"])
    attributes:
      - key: attributes["function.name"]
```

**3. Histogram (Distribution)**
```yaml
- name: allocation.size.distribution
  unit: bytes
  histogram:
    count: Int(attributes["alloc.count"])
    value: Double(attributes["alloc.size"])
    attributes:
      - key: attributes["function.name"]
```

**4. Exponential Histogram**
```yaml
- name: cpu.sample.distribution
  unit: ns
  exponentialhistogram:
    count: Int(attributes["sample.count"])
    value: Double(value_double)
    attributes:
      - key: attributes["function.name"]
```

#### Advanced Examples

**CPU profiling metrics:**
```yaml
signaltometrics:
  profiles:
    # Total CPU time by service
    - name: cpu.time.by.service
      unit: ns
      sum:
        value: value_double
        attributes:
          - key: resource.attributes["service.name"]
          - key: resource.attributes["k8s.namespace.name"]
    
    # CPU time by function and service
    - name: cpu.time.by.function
      unit: ns
      sum:
        value: value_double
        attributes:
          - key: attributes["function.name"]
          - key: resource.attributes["service.name"]
    
    # Thread activity
    - name: thread.activity.count
      sum:
        value: "1"
        attributes:
          - key: attributes["thread.id"]
          - key: attributes["thread.name"]
          - key: resource.attributes["service.name"]
```

**Memory profiling metrics:**
```yaml
signaltometrics:
  profiles:
    # Total allocated bytes
    - name: memory.allocated.total
      unit: bytes
      sum:
        value: Double(attributes["alloc.size"])
        attributes:
          - key: attributes["function.name"]
          - key: resource.attributes["service.name"]
    
    # Allocation size distribution
    - name: memory.allocation.size
      unit: bytes
      histogram:
        count: Int(attributes["alloc.count"])
        value: Double(attributes["alloc.size"])
        buckets: [1024, 4096, 16384, 65536, 262144, 1048576]
        attributes:
          - key: attributes["function.name"]
```

**Conditional metrics:**
```yaml
signaltometrics:
  profiles:
    # Only high-CPU functions
    - name: cpu.time.hot.functions
      unit: ns
      sum:
        value: value_double
        attributes:
          - key: attributes["function.name"]
        conditions:
          - IsDouble(value_double)
          - value_double > 100000000  # > 100ms
```

#### Pipeline Configuration

```yaml
service:
  pipelines:
    # Profile pipeline
    profiles:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlp/profiling-backend, signaltometrics]
    
    # Metrics from profiles pipeline
    metrics/from-profiles:
      receivers: [signaltometrics]
      processors: [batch]
      exporters: [otlphttp/prometheus]
```

**[Full signal2metric documentation →](signal2metric.md)**

---

### 2. Count Connector

**Purpose:** Count profile records for monitoring

**Status:** ⚠️ Experimental  
**Profiling Support:** ✅ Supported (since v0.120.0)

#### Configuration

```yaml
connectors:
  count:
    profiles:
      profile.count:
        description: "Number of profiles processed"
      
      profile.sample.count:
        description: "Number of profile samples"
        
      profile.resource.count:
        description: "Number of unique resources"
```

#### Use Cases

- Pipeline validation
- Debugging data flow
- Volume monitoring
- Cost tracking

---

## Complete Pipeline Example

Here's a production-ready configuration using all major components:

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317

processors:
  # 1. Detect resources
  resourcedetection:
    detectors: [env, system, kubernetes, gcp]
    timeout: 5s
  
  # 2. Enrich with K8s metadata
  k8sattributes:
    auth_type: serviceAccount
    extract:
      metadata:
        - k8s.namespace.name
        - k8s.pod.name
        - k8s.deployment.name
      labels:
        - tag_name: app
          key: app
          from: pod
  
  # 3. Transform and normalize
  transform/profiles:
    profile_statements:
      - context: resource
        statements:
          - set(attributes["service.name"], Lower(attributes["service.name"]))
          - set(attributes["env"], "prod") where attributes["k8s.namespace.name"] == "production"
      
      - context: profile
        statements:
          - set(attributes["duration_ms"], (end_time_unix_nano - start_time_unix_nano) / 1000000)
          - set(attributes["function.name"], replace_pattern(attributes["function.name"], "", ""))
  
  # 4. Filter noise
  filter/profiles:
    profiles:
      exclude:
        match_type: expr
        expressions:
          - 'resource.attributes["k8s.namespace.name"] == "kube-system"'
          - 'attributes["thread.name"] == "idle"'
  
  # 5. Limit memory
  memory_limiter:
    check_interval: 1s
    limit_mib: 1024
    spike_limit_mib: 256
  
  # 6. Batch for efficiency
  batch:
    timeout: 10s
    send_batch_size: 100

connectors:
  # Extract metrics from profiles
  signaltometrics:
    profiles:
      - name: cpu.time.by.function
        unit: ns
        sum:
          value: value_double
          attributes:
            - key: attributes["function.name"]
            - key: resource.attributes["service.name"]
            - key: resource.attributes["env"]
      
      - name: profile.sample.count
        sum:
          value: "1"
          attributes:
            - key: resource.attributes["service.name"]
  
  # Count profiles for monitoring
  count:
    profiles:
      profile.count:
        description: "Profiles processed"

exporters:
  # Profiling backend
  otlp/pyroscope:
    endpoint: pyroscope:4317
  
  # Metrics backend
  otlphttp/prometheus:
    endpoint: http://prometheus:9090/api/v1/otlp
  
  # Debug
  debug:
    verbosity: basic
    sampling_initial: 5
    sampling_thereafter: 200

service:
  telemetry:
    profiles:
      enabled: true
  
  pipelines:
    # Main profile pipeline
    profiles:
      receivers: [otlp]
      processors:
        - memory_limiter
        - resourcedetection
        - k8sattributes
        - transform/profiles
        - filter/profiles
        - batch
      exporters:
        - otlp/pyroscope
        - signaltometrics
        - count
        - debug
    
    # Metrics from profiles
    metrics/from-profiles:
      receivers: [signaltometrics, count]
      processors: [batch]
      exporters: [otlphttp/prometheus]
```

---

## Processor Ordering

**Recommended order:**

1. **memory_limiter** - Protect collector first
2. **resourcedetection** - Add system/cloud metadata
3. **k8sattributes** - Add Kubernetes metadata
4. **transform** - Normalize and enrich
5. **filter** - Remove unwanted data
6. **batch** - Optimize transmission

**Rationale:**
- Memory limit first to prevent OOM
- Enrich before filtering (need metadata for filter conditions)
- Filter before batching (reduce data to batch)
- Batch last for efficiency

---

## Next Steps

- **[signal2metric Deep Dive →](signal2metric.md)** - Advanced metric extraction
- **[OTTL Guide →](ottl-support.md)** - Transform profiling data
- **[Examples →](../examples/debug-output.md)** - See it in action

## Resources

- [Collector Processors](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/processor)
- [Collector Connectors](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/connector)
- [OTTL Reference](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/pkg/ottl)