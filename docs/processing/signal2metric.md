# signal2metric Connector: Deep Dive

The **signal2metric connector** is the most powerful tool for extracting actionable metrics from profiling data. This page provides comprehensive coverage of its capabilities.

## Why signal2metric?

Profiling provides rich, detailed data about code execution, but this data is best consumed in two ways:

1. **Flame graphs** - Visual exploration of call stacks (use profiling backends)
2. **Time-series metrics** - Quantitative analysis over time (use signal2metric)

```mermaid
graph LR
    A[Profile Samples] --> B[signal2metric]
    B --> C[CPU Time Metrics]
    B --> D[Memory Metrics]
    B --> E[Thread Count Metrics]
    B --> F[Custom Metrics]
    
    C --> G[Prometheus/Grafana]
    D --> G
    E --> G
    F --> G
    
    style A fill:#f3e5f5
    style B fill:#fff3e0
    style G fill:#e8f5e9
```

**Benefits:**
- ✅ Set alerts on CPU hotspots
- ✅ Track performance trends over time
- ✅ Compare before/after deployments
- ✅ Correlate with other metrics
- ✅ Create SLOs based on profiling data

---

## Basic Concepts

### How It Works

```yaml
# Input: Profile with samples
Sample:
  value: [1500000]  # 1.5ms CPU time
  attributes:
    function.name: "handleRequest"
    service.name: "payment-api"

# signal2metric extracts →

# Output: Metric
cpu.time.by.function{
  function_name="handleRequest",
  service_name="payment-api"
} = 1500000
```

### Configuration Structure

```yaml
connectors:
  signaltometrics:
    profiles:
      - name: 
        description: 
        unit: 
        :
          value: 
          attributes:
            - key: 
          conditions:  # Optional
            - 
```

---

## Metric Types

### 1. Sum (Cumulative Counter)

**Use case:** Track total accumulation over time (CPU time, bytes allocated, etc.)

```yaml
signaltometrics:
  profiles:
    - name: cpu.time.total
      description: "Total CPU time consumed"
      unit: ns
      sum:
        value: value_double  # The sample value
        attributes:
          - key: attributes["function.name"]
          - key: resource.attributes["service.name"]
```

**Resulting metric:**
```promql
cpu_time_total{
  function_name="handleRequest",
  service_name="payment-api"
}
```

**PromQL queries:**
```promql
# Rate of CPU consumption
rate(cpu_time_total[5m])

# Top CPU-consuming functions
topk(10, rate(cpu_time_total[5m]))

# CPU time by service
sum by (service_name) (rate(cpu_time_total[5m]))
```

---

### 2. Gauge (Instantaneous Value)

**Use case:** Current state at a point in time (active threads, current memory, etc.)

```yaml
signaltometrics:
  profiles:
    - name: memory.heap.current
      description: "Current heap memory usage"
      unit: bytes
      gauge:
        value: Double(attributes["heap.size"])
        attributes:
          - key: resource.attributes["service.name"]
          - key: resource.attributes["k8s.pod.name"]
```

**Resulting metric:**
```promql
memory_heap_current{
  service_name="payment-api",
  k8s_pod_name="payment-api-7d8f9-xyz"
}
```

**PromQL queries:**
```promql
# Current memory usage
memory_heap_current

# Average memory by service
avg by (service_name) (memory_heap_current)

# Memory usage over 1GB
memory_heap_current > 1e9
```

---

### 3. Histogram (Distribution)

**Use case:** Understand distribution of values (allocation sizes, function durations, etc.)

```yaml
signaltometrics:
  profiles:
    - name: allocation.size.distribution
      description: "Distribution of memory allocation sizes"
      unit: bytes
      histogram:
        count: Int(attributes["alloc.count"])  # Number of observations
        value: Double(attributes["alloc.size"])  # Value to observe
        buckets: [1024, 4096, 16384, 65536, 262144, 1048576]  # Optional
        attributes:
          - key: attributes["function.name"]
```

**Resulting metrics:**
```promql
allocation_size_distribution_bucket{le="1024", function_name="parseJSON"} 100
allocation_size_distribution_bucket{le="4096", function_name="parseJSON"} 250
allocation_size_distribution_bucket{le="+Inf", function_name="parseJSON"} 300
allocation_size_distribution_sum{function_name="parseJSON"} 524288
allocation_size_distribution_count{function_name="parseJSON"} 300
```

**PromQL queries:**
```promql
# P95 allocation size
histogram_quantile(0.95, rate(allocation_size_distribution_bucket[5m]))

# Average allocation size
rate(allocation_size_distribution_sum[5m]) / rate(allocation_size_distribution_count[5m])

# Percentage of allocations > 64KB
sum(rate(allocation_size_distribution_bucket{le="65536"}[5m])) / 
sum(rate(allocation_size_distribution_count[5m]))
```

---

### 4. Exponential Histogram (Wide Range Distribution)

**Use case:** When values span many orders of magnitude

```yaml
signaltometrics:
  profiles:
    - name: cpu.sample.distribution
      description: "Distribution of CPU sample values"
      unit: ns
      exponentialhistogram:
        count: Int(attributes["sample.count"])
        value: Double(value_double)
        attributes:
          - key: attributes["function.name"]
```

**Benefits over regular histogram:**
- ✅ Better resolution across wide ranges (1ns to 1s)
- ✅ Automatic bucket sizing
- ✅ More storage efficient

---

## Real-World Examples

### Example 1: CPU Profiling Dashboard

```yaml
signaltometrics:
  profiles:
    # 1. Total CPU time by service
    - name: cpu.time.by.service
      description: "CPU time per service"
      unit: ns
      sum:
        value: value_double
        attributes:
          - key: resource.attributes["service.name"]
          - key: resource.attributes["deployment.environment"]
    
    # 2. CPU time by function
    - name: cpu.time.by.function
      description: "CPU time per function"
      unit: ns
      sum:
        value: value_double
        attributes:
          - key: attributes["function.name"]
          - key: resource.attributes["service.name"]
    
    # 3. CPU time by package
    - name: cpu.time.by.package
      description: "CPU time per package"
      unit: ns
      sum:
        value: value_double
        attributes:
          # Extract package from function name
          - key: Split(attributes["function.name"], ".")[0]
            as: package
          - key: resource.attributes["service.name"]
    
    # 4. Profile sample count
    - name: profile.samples.total
      description: "Total profile samples collected"
      sum:
        value: "1"
        attributes:
          - key: resource.attributes["service.name"]
          - key: attributes["profile.type"]
```

**Grafana Dashboard:**
```json
{
  "panels": [
    {
      "title": "CPU Time by Service",
      "targets": [{
        "expr": "sum by (service_name) (rate(cpu_time_by_service[5m]))"
      }]
    },
    {
      "title": "Top 10 CPU Functions",
      "targets": [{
        "expr": "topk(10, sum by (function_name, service_name) (rate(cpu_time_by_function[5m])))"
      }]
    },
    {
      "title": "CPU Time by Package",
      "targets": [{
        "expr": "sum by (package, service_name) (rate(cpu_time_by_package[5m]))"
      }]
    }
  ]
}
```

---

### Example 2: Memory Profiling Metrics

```yaml
signaltometrics:
  profiles:
    # 1. Total allocated bytes
    - name: memory.allocated.total
      description: "Total memory allocated"
      unit: bytes
      sum:
        value: Double(attributes["alloc.size"])
        attributes:
          - key: attributes["function.name"]
          - key: resource.attributes["service.name"]
    
    # 2. Allocation count
    - name: memory.allocation.count
      description: "Number of allocations"
      sum:
        value: Int(attributes["alloc.count"])
        attributes:
          - key: attributes["function.name"]
          - key: resource.attributes["service.name"]
    
    # 3. Allocation size distribution
    - name: memory.allocation.size
      description: "Distribution of allocation sizes"
      unit: bytes
      histogram:
        count: Int(attributes["alloc.count"])
        value: Double(attributes["alloc.size"])
        attributes:
          - key: attributes["function.name"]
    
    # 4. Large allocations (> 1MB)
    - name: memory.large.allocations
      description: "Large allocations over 1MB"
      unit: bytes
      sum:
        value: Double(attributes["alloc.size"])
        attributes:
          - key: attributes["function.name"]
        conditions:
          - Double(attributes["alloc.size"]) > 1048576
```

**Alerts:**
```yaml
# Prometheus alerting rules
groups:
  - name: memory_profiling
    rules:
      - alert: HighMemoryAllocation
        expr: |
          rate(memory_allocated_total[5m]) > 100e6  # > 100MB/sec
        annotations:
          summary: "High memory allocation rate"
          description: "{{ $labels.service_name }} allocating {{ $value }} bytes/sec"
      
      - alert: LargeAllocationsIncreasing
        expr: |
          rate(memory_large_allocations[5m]) > 10e6  # > 10MB/sec in >1MB chunks
        annotations:
          summary: "Large allocations detected"
```

---

### Example 3: Thread Activity Tracking

```yaml
signaltometrics:
  profiles:
    # 1. Active thread count
    - name: thread.active.count
      description: "Number of active threads"
      sum:
        value: "1"
        attributes:
          - key: attributes["thread.id"]
          - key: attributes["thread.name"]
          - key: resource.attributes["service.name"]
    
    # 2. Thread activity by name
    - name: thread.activity.by.name
      description: "Thread activity grouped by name"
      sum:
        value: "1"
        attributes:
          - key: attributes["thread.name"]
          - key: resource.attributes["service.name"]
    
    # 3. GC thread activity (Go-specific)
    - name: thread.gc.activity
      description: "Garbage collector thread activity"
      sum:
        value: "1"
        attributes:
          - key: resource.attributes["service.name"]
        conditions:
          - attributes["function.name"] starts with "runtime.gc"
```

---

### Example 4: Conditional Metrics

```yaml
signaltometrics:
  profiles:
    # Only track high-CPU functions
    - name: cpu.time.hot.functions
      description: "CPU time for functions using > 100ms"
      unit: ns
      sum:
        value: value_double
        attributes:
          - key: attributes["function.name"]
          - key: resource.attributes["service.name"]
        conditions:
          - IsDouble(value_double)
          - value_double > 100000000  # > 100ms
    
    # Track only production profiles
    - name: cpu.time.production
      description: "CPU time in production only"
      unit: ns
      sum:
        value: value_double
        attributes:
          - key: attributes["function.name"]
        conditions:
          - resource.attributes["deployment.environment"] == "production"
    
    # Track network-related functions
    - name: cpu.time.network
      description: "CPU time in network functions"
      unit: ns
      sum:
        value: value_double
        attributes:
          - key: attributes["function.name"]
        conditions:
          - attributes["function.name"] contains "net."
```

---

## Advanced Techniques

### 1. Computed Attributes

```yaml
signaltometrics:
  profiles:
    - name: cpu.time.categorized
      description: "CPU time categorized by type"
      unit: ns
      sum:
        value: value_double
        attributes:
          # Categorize functions
          - key: |
              if attributes["function.name"] starts with "runtime." then "runtime"
              else if attributes["function.name"] starts with "net." then "network"
              else if attributes["function.name"] starts with "encoding." then "serialization"
              else "application"
            as: category
          - key: resource.attributes["service.name"]
```

### 2. Aggregated Metrics

```yaml
signaltometrics:
  profiles:
    # Average CPU per sample
    - name: cpu.time.avg.per.sample
      description: "Average CPU time per sample"
      unit: ns
      gauge:
        value: value_double / Int(attributes["sample.count"])
        attributes:
          - key: attributes["function.name"]
```

### 3. Multi-Dimensional Metrics

```yaml
signaltometrics:
  profiles:
    - name: cpu.time.multi.dimensional
      description: "CPU time with rich dimensions"
      unit: ns
      sum:
        value: value_double
        attributes:
          # Service dimensions
          - key: resource.attributes["service.name"]
          - key: resource.attributes["service.version"]
          
          # Infrastructure dimensions
          - key: resource.attributes["k8s.namespace.name"]
          - key: resource.attributes["k8s.pod.name"]
          - key: resource.attributes["host.name"]
          
          # Code dimensions
          - key: attributes["function.name"]
          - key: Split(attributes["function.name"], ".")[0]
            as: package
          
          # Runtime dimensions
          - key: attributes["thread.name"]
          - key: attributes["runtime.name"]
```

---

## Cardinality Management

### The Cardinality Problem

⚠️ **High cardinality = expensive!**

```yaml
# BAD: Unique per request
attributes:
  - key: attributes["request.id"]  # ❌ Millions of unique values
  - key: attributes["timestamp"]   # ❌ Every sample different

# GOOD: Bounded cardinality
attributes:
  - key: attributes["function.name"]  # ✅ Hundreds of values
  - key: resource.attributes["service.name"]  # ✅ Tens of values
```

### Cardinality Reduction Strategies

**1. Aggregate at higher level:**
```yaml
# Instead of per-thread metrics
- key: attributes["thread.id"]  # ❌ High cardinality

# Use thread name (lower cardinality)
- key: attributes["thread.name"]  # ✅ Lower cardinality
```

**2. Filter out high-cardinality attributes:**
```yaml
# Drop unique identifiers
conditions:
  - attributes["request.id"] == nil  # Only samples without request IDs
```

**3. Use OTTL to normalize:**
```yaml
# Before signal2metric, in transform processor
- set(attributes["function.name"], replace_pattern(attributes["function.name"], "", ""))
# Converts "func", "func" → "func"
```

**4. Sample high-cardinality data:**
```yaml
# Only sample 10% of high-cardinality data
conditions:
  - Hash(attributes["unique.id"]) % 10 == 0
```

---

## Performance Optimization

### 1. Minimize Attribute Extraction

```yaml
# ❌ Inefficient: Many attributes
attributes:
  - key: resource.attributes["service.name"]
  - key: resource.attributes["service.version"]
  - key: resource.attributes["service.namespace"]
  - key: resource.attributes["deployment.environment"]
  - key: resource.attributes["k8s.namespace.name"]
  - key: resource.attributes["k8s.pod.name"]
  - key: resource.attributes["k8s.deployment.name"]
  # ... 20 more attributes

# ✅ Efficient: Only what you need
attributes:
  - key: resource.attributes["service.name"]
  - key: resource.attributes["deployment.environment"]
  - key: attributes["function.name"]
```

### 2. Use Conditions Wisely

```yaml
# ✅ Fast: Simple comparison
conditions:
  - value_double > 1000000

# ⚠️ Slower: Regex
conditions:
  - IsMatch(attributes["function.name"], "^runtime\\.")

# ❌ Slow: Complex nested conditions
conditions:
  - IsMatch(attributes["a"], "pattern1") and 
    IsMatch(attributes["b"], "pattern2") and
    IsMatch(attributes["c"], "pattern3")
```

### 3. Pre-Filter in Pipeline

```yaml
# Filter BEFORE signal2metric
processors:
  filter/profiles:
    profiles:
      exclude:
        match_type: expr
        expressions:
          - 'attributes["thread.name"] == "idle"'

# Then signal2metric processes less data
connectors:
  signaltometrics:
    # ... metrics config
```

---

## Complete Production Example

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317

processors:
  # Enrich first
  k8sattributes:
    auth_type: serviceAccount
    extract:
      metadata:
        - k8s.namespace.name
        - k8s.pod.name
        - k8s.deployment.name
  
  # Normalize
  transform/profiles:
    profile_statements:
      - context: resource
        statements:
          - set(attributes["env"], "prod") where attributes["k8s.namespace.name"] == "production"
      - context: profile
        statements:
          - set(attributes["function.name"], replace_pattern(attributes["function.name"], "", ""))
  
  # Filter noise
  filter/profiles:
    profiles:
      exclude:
        match_type: expr
        expressions:
          - 'attributes["thread.name"] == "idle"'
  
  # Batch
  batch:
    timeout: 10s
    send_batch_size: 100

connectors:
  signaltometrics:
    profiles:
      # CPU metrics
      - name: cpu.time.by.service
        unit: ns
        sum:
          value: value_double
          attributes:
            - key: resource.attributes["service.name"]
            - key: resource.attributes["env"]
      
      - name: cpu.time.by.function
        unit: ns
        sum:
          value: value_double
          attributes:
            - key: attributes["function.name"]
            - key: resource.attributes["service.name"]
        conditions:
          - value_double > 10000000  # Only > 10ms
      
      # Memory metrics
      - name: memory.allocated
        unit: bytes
        sum:
          value: Double(attributes["alloc.size"])
          attributes:
            - key: attributes["function.name"]
            - key: resource.attributes["service.name"]
      
      # Thread metrics
      - name: thread.count
        sum:
          value: "1"
          attributes:
            - key: attributes["thread.name"]
            - key: resource.attributes["service.name"]
      
      # Profile metadata
      - name: profile.sample.count
        sum:
          value: "1"
          attributes:
            - key: resource.attributes["service.name"]
            - key: resource.attributes["k8s.namespace.name"]

exporters:
  otlp/pyroscope:
    endpoint: pyroscope:4317
  
  otlphttp/prometheus:
    endpoint: http://prometheus:9090/api/v1/otlp

service:
  telemetry:
    profiles:
      enabled: true
  
  pipelines:
    profiles:
      receivers: [otlp]
      processors: [k8sattributes, transform/profiles, filter/profiles, batch]
      exporters: [otlp/pyroscope, signaltometrics]
    
    metrics/from-profiles:
      receivers: [signaltometrics]
      processors: [batch]
      exporters: [otlphttp/prometheus]
```

---

## Troubleshooting

### Issue: No Metrics Generated

**Check:**
1. Feature gate enabled: `--feature-gates=service.profilesSupport`
2. Pipeline configured correctly
3. Profiles have values: `values: []` means no metrics
4. Conditions not too restrictive

**Debug:**
```yaml
exporters:
  debug:
    verbosity: detailed

service:
  pipelines:
    metrics/from-profiles:
      receivers: [signaltometrics]
      exporters: [debug]  # See what's generated
```

### Issue: High Cardinality

**Symptoms:**
- Prometheus complaining about series
- High memory usage
- Slow queries

**Solution:**
```yaml
# Add cardinality limit
processors:
  transform/limit:
    metric_statements:
      - context: datapoint
        statements:
          # Drop high-cardinality labels
          - delete_key(attributes, "request.id")
          - delete_key(attributes, "trace.id")
```

### Issue: Metrics Don't Match Profiles

**Cause:** Different aggregation windows

**Solution:** Understand the difference:
- Profiles: Snapshot over collection period
- Metrics: Rate over query period

```promql
# Use rate() to align with profile collection
rate(cpu_time_total[30s])  # Match 30s profile duration
```

---

## Next Steps

- **[OTTL Guide →](ottl-support.md)** - Transform data before extraction
- **[Processors →](processors-connectors.md)** - Complete processor list
- **[CPU Use Case →](../usecases/cpu-profiling.md)** - Practical examples

## Resources

- [signal2metric Connector](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/connector/signaltometricconnector)
- [OTTL Functions](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/main/pkg/ottl/ottlfuncs/README.md)
- [Prometheus Best Practices](https://prometheus.io/docs/practices/naming/)