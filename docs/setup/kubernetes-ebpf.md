# Kubernetes Setup with eBPF Profiler

This guide shows you how to deploy continuous profiling in your Kubernetes cluster using the OpenTelemetry eBPF profiler and collector.

## Architecture Overview

```mermaid
graph TD
    A[Kubernetes Node] --> B[eBPF Profiler DaemonSet]
    B --> |Profiles all pods| C[Pod 1: Go App]
    B --> |on this node| D[Pod 2: Java App]
    B --> E[Pod 3: Python App]
    B --> F[Pod 4: Node.js App]
    
    B --> |OTLP/gRPC| G[OTel Collector]
    G --> |Process & Export| H[Profiling Backend]
    G --> |Extract Metrics| I[Prometheus]
    
    style A fill:#e3f2fd
    style B fill:#fff3e0
    style G fill:#f3e5f5
    style H fill:#e8f5e9
```

**Key Components:**

1. **eBPF Profiler (DaemonSet)**: Runs on every node, profiles all pods
2. **OpenTelemetry Collector**: Receives, processes, and exports profiles
3. **Profiling Backend**: Stores and visualizes profiles (Pyroscope, Parca, etc.)

## Prerequisites

### Cluster Requirements

- ✅ Kubernetes 1.20+
- ✅ Linux kernel 4.19+ (5.8+ recommended for best eBPF support)
- ✅ Kernel headers installed on nodes
- ✅ BPF filesystem mounted (usually automatic)

### Check Kernel Version

```bash
# On each node
kubectl get nodes -o wide

# Or check directly
ssh node1 'uname -r'
# Output: 5.15.0-76-generic (✅ Good!)
```

### Verify eBPF Support

```bash
# Deploy test pod
kubectl run ebpf-test --image=alpine --rm -it -- sh

# Inside pod, check for BPF filesystem
mount | grep bpf
# Should see: bpf on /sys/fs/bpf type bpf (rw,nosuid,nodev,noexec,relatime,mode=700)
```

## Deployment Methods

### Method 1: Helm Chart (Recommended)

#### Step 1: Add Helm Repository

```bash
helm repo add open-telemetry https://open-telemetry.github.io/opentelemetry-helm-charts
helm repo update
```

#### Step 2: Create Values File

Create `profiling-values.yaml`:

```yaml
# eBPF Profiler Configuration
mode: daemonset

image:
  repository: otel/opentelemetry-ebpf-profiler
  tag: v0.1.0
  pullPolicy: IfNotPresent

# Profiling configuration
config:
  # Sampling frequency (Hz)
  samplingFrequency: 19  # ~every 52ms
  
  # Send profiles to collector
  exporterEndpoint: "otel-collector.observability.svc.cluster.local:4317"
  exporterInterval: "10s"
  
  # Resource detection
  resourceDetection:
    enabled: true
    detectors:
      - env
      - kubernetes

# Resource limits
resources:
  limits:
    cpu: 1000m
    memory: 512Mi
  requests:
    cpu: 100m
    memory: 128Mi

# Security context
securityContext:
  privileged: true  # Required for eBPF
  capabilities:
    add:
      - SYS_ADMIN
      - SYS_RESOURCE
      - SYS_PTRACE

# Tolerations for control plane nodes (optional)
tolerations:
  - effect: NoSchedule
    operator: Exists

# Node selector (optional - profile only specific nodes)
# nodeSelector:
#   profile: "true"
```

#### Step 3: Install

```bash
helm install ebpf-profiler open-telemetry/opentelemetry-ebpf-profiler \
  --namespace observability \
  --create-namespace \
  --values profiling-values.yaml
```

#### Step 4: Verify Deployment

```bash
# Check DaemonSet
kubectl get daemonset -n observability ebpf-profiler

# Check pods (should be one per node)
kubectl get pods -n observability -l app=ebpf-profiler

# View logs
kubectl logs -n observability -l app=ebpf-profiler --tail=50
```

---

### Method 2: Manual Kubernetes Manifests

#### Create Namespace

```yaml
# namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: observability
```

#### ServiceAccount & RBAC

```yaml
# rbac.yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: ebpf-profiler
  namespace: observability
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: ebpf-profiler
rules:
  - apiGroups: [""]
    resources: ["pods", "nodes"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: ebpf-profiler
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: ebpf-profiler
subjects:
  - kind: ServiceAccount
    name: ebpf-profiler
    namespace: observability
```

#### DaemonSet Configuration

```yaml
# daemonset.yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: ebpf-profiler
  namespace: observability
  labels:
    app: ebpf-profiler
spec:
  selector:
    matchLabels:
      app: ebpf-profiler
  template:
    metadata:
      labels:
        app: ebpf-profiler
    spec:
      serviceAccountName: ebpf-profiler
      hostPID: true  # Required to see all processes
      hostNetwork: true  # Optional, for better performance
      
      containers:
      - name: profiler
        image: otel/opentelemetry-ebpf-profiler:v0.1.0
        
        env:
        # Collector endpoint
        - name: OTEL_EXPORTER_OTLP_ENDPOINT
          value: "otel-collector.observability.svc.cluster.local:4317"
        
        # Sampling configuration
        - name: PROFILING_SAMPLING_FREQUENCY
          value: "19"  # Hz
        
        # Resource attributes
        - name: OTEL_RESOURCE_ATTRIBUTES
          value: "service.name=ebpf-profiler,deployment.environment=production"
        
        # Kubernetes metadata
        - name: KUBERNETES_NODE_NAME
          valueFrom:
            fieldRef:
              fieldPath: spec.nodeName
        - name: KUBERNETES_NAMESPACE
          valueFrom:
            fieldRef:
              fieldPath: metadata.namespace
        
        securityContext:
          privileged: true
          capabilities:
            add:
              - SYS_ADMIN
              - SYS_RESOURCE
              - SYS_PTRACE
              - NET_ADMIN
              - IPC_LOCK
        
        resources:
          limits:
            cpu: 1000m
            memory: 512Mi
          requests:
            cpu: 100m
            memory: 128Mi
        
        volumeMounts:
        - name: sys
          mountPath: /sys
          readOnly: true
        - name: modules
          mountPath: /lib/modules
          readOnly: true
        - name: debugfs
          mountPath: /sys/kernel/debug
        - name: cgroup
          mountPath: /sys/fs/cgroup
          readOnly: true
      
      volumes:
      - name: sys
        hostPath:
          path: /sys
      - name: modules
        hostPath:
          path: /lib/modules
      - name: debugfs
        hostPath:
          path: /sys/kernel/debug
      - name: cgroup
        hostPath:
          path: /sys/fs/cgroup
      
      tolerations:
      - effect: NoSchedule
        operator: Exists
```

#### Deploy

```bash
kubectl apply -f namespace.yaml
kubectl apply -f rbac.yaml
kubectl apply -f daemonset.yaml
```

---

## OpenTelemetry Collector Setup

### Collector Configuration for Profiles

```yaml
# otel-collector-config.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: otel-collector-config
  namespace: observability
data:
  config.yaml: |
    receivers:
      otlp:
        protocols:
          grpc:
            endpoint: 0.0.0.0:4317
          http:
            endpoint: 0.0.0.0:4318
    
    processors:
      # Batch profiles for efficiency
      batch:
        timeout: 10s
        send_batch_size: 100
      
      # Add Kubernetes metadata
      k8sattributes:
        auth_type: serviceAccount
        passthrough: false
        extract:
          metadata:
            - k8s.namespace.name
            - k8s.pod.name
            - k8s.pod.uid
            - k8s.pod.start_time
            - k8s.deployment.name
            - k8s.node.name
          labels:
            - tag_name: app.label.component
              key: app.kubernetes.io/component
              from: pod
      
      # Detect additional resources
      resourcedetection:
        detectors: [env, system, kubernetes]
        timeout: 5s
        override: false
      
      # Filter out test namespaces (optional)
      filter/profiles:
        profiles:
          exclude:
            match_type: strict
            resource_attributes:
              - key: k8s.namespace.name
                value: "kube-system"
    
    connectors:
      # Extract metrics from profiles
      signaltometrics:
        profiles:
          - name: cpu.time.by.function
            description: "CPU time per function"
            unit: ns
            sum:
              value: value_double
              attributes:
                - key: attributes["function.name"]
                - key: attributes["thread.name"]
                - key: resource.attributes["service.name"]
                - key: resource.attributes["k8s.pod.name"]
          
          - name: profile.samples.count
            description: "Number of profile samples"
            sum:
              value: "1"
              attributes:
                - key: resource.attributes["service.name"]
                - key: resource.attributes["k8s.namespace.name"]
    
    exporters:
      # Export to Grafana Pyroscope
      otlp/pyroscope:
        endpoint: pyroscope.observability.svc.cluster.local:4317
        tls:
          insecure: true
      
      # Export metrics to Prometheus
      otlphttp/prometheus:
        endpoint: http://prometheus.observability.svc.cluster.local:9090/api/v1/otlp
      
      # Debug exporter (optional)
      debug:
        verbosity: basic
        sampling_initial: 5
        sampling_thereafter: 200
    
    service:
      telemetry:
        logs:
          level: info
        # Enable profiling signal support
        profiles:
          enabled: true
      
      pipelines:
        # Profile pipeline
        profiles:
          receivers: [otlp]
          processors: [k8sattributes, resourcedetection, batch, filter/profiles]
          exporters: [otlp/pyroscope, signaltometrics, debug]
        
        # Metrics from profiles pipeline
        metrics/from-profiles:
          receivers: [signaltometrics]
          processors: [batch]
          exporters: [otlphttp/prometheus]
```

### Deploy Collector

```bash
# Apply ConfigMap
kubectl apply -f otel-collector-config.yaml

# Deploy collector (using Helm)
helm install otel-collector open-telemetry/opentelemetry-collector \
  --namespace observability \
  --set mode=deployment \
  --set configMap.existingName=otel-collector-config \
  --set service.type=ClusterIP \
  --set ports.otlp-grpc.enabled=true \
  --set ports.otlp-grpc.containerPort=4317 \
  --set ports.otlp-grpc.servicePort=4317 \
  --set resources.limits.cpu=2000m \
  --set resources.limits.memory=2Gi \
  --set "command.extraArgs={--feature-gates=service.profilesSupport}"
```

---

## Profiling Backend Setup

### Option 1: Grafana Pyroscope

```yaml
# pyroscope.yaml
apiVersion: v1
kind: Service
metadata:
  name: pyroscope
  namespace: observability
spec:
  selector:
    app: pyroscope
  ports:
    - name: http
      port: 4040
      targetPort: 4040
    - name: otlp-grpc
      port: 4317
      targetPort: 4317
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: pyroscope
  namespace: observability
spec:
  replicas: 1
  selector:
    matchLabels:
      app: pyroscope
  template:
    metadata:
      labels:
        app: pyroscope
    spec:
      containers:
      - name: pyroscope
        image: grafana/pyroscope:latest
        ports:
        - containerPort: 4040
          name: http
        - containerPort: 4317
          name: otlp-grpc
        env:
        - name: PYROSCOPE_STORAGE_PATH
          value: /var/lib/pyroscope
        - name: PYROSCOPE_RECEIVE_PROFILES_OTLP_ENABLED
          value: "true"
        volumeMounts:
        - name: storage
          mountPath: /var/lib/pyroscope
        resources:
          limits:
            cpu: 2000m
            memory: 4Gi
          requests:
            cpu: 500m
            memory: 1Gi
      volumes:
      - name: storage
        persistentVolumeClaim:
          claimName: pyroscope-storage
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pyroscope-storage
  namespace: observability
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 50Gi
```

Deploy:
```bash
kubectl apply -f pyroscope.yaml
```

### Option 2: Parca

```bash
helm repo add parca https://parca-dev.github.io/helm-charts
helm install parca parca/parca \
  --namespace observability \
  --set server.otlp.enabled=true
```

---

## Validation & Testing

### 1. Check eBPF Profiler Status

```bash
# Verify DaemonSet is running
kubectl get ds -n observability ebpf-profiler

# Check pod logs
kubectl logs -n observability -l app=ebpf-profiler --tail=100

# Expected output:
# INFO Starting eBPF profiler
# INFO Loaded eBPF programs successfully
# INFO Profiling PID 1234 (otelcol-contrib)
# INFO Profiling PID 5678 (java)
# INFO Sending profiles to otel-collector:4317
```

### 2. Verify Collector Reception

```bash
# Check collector logs
kubectl logs -n observability -l app.kubernetes.io/name=opentelemetry-collector --tail=100

# Expected output:
# INFO Profiles received  {"resource profiles": 8, "sample records": 36}
# INFO Exporting profiles  {"endpoint": "pyroscope:4317"}
```

### 3. Query Profiling Backend

```bash
# Port-forward Pyroscope
kubectl port-forward -n observability svc/pyroscope 4040:4040

# Open browser
open http://localhost:4040
```

### 4. Test Profile Generation

Deploy a test application:

```yaml
# test-app.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: cpu-burner
  namespace: default
spec:
  replicas: 1
  selector:
    matchLabels:
      app: cpu-burner
  template:
    metadata:
      labels:
        app: cpu-burner
    spec:
      containers:
      - name: burner
        image: golang:1.21
        command:
          - /bin/sh
          - -c
          - |
            cat <<EOF > /tmp/burn.go
            package main
            import "time"
            func burn() {
              for i := 0; i < 1000000; i++ {
                _ = i * i
              }
            }
            func main() {
              for {
                burn()
                time.Sleep(10 * time.Millisecond)
              }
            }
            EOF
            go run /tmp/burn.go
        resources:
          limits:
            cpu: 500m
```

Deploy and verify:
```bash
kubectl apply -f test-app.yaml

# Wait 30 seconds, then check Pyroscope
# You should see profiles for "cpu-burner"
```

---

## Troubleshooting

### Issue: eBPF Profiler Pods Not Starting

**Check kernel version:**
```bash
kubectl get nodes -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.nodeInfo.kernelVersion}{"\n"}{end}'
```

**Solution:** Upgrade kernel to 4.19+ or use nodes with compatible kernels.

### Issue: Permission Denied

**Error:** `failed to load eBPF program: operation not permitted`

**Solution:** Ensure `privileged: true` and correct capabilities:
```yaml
securityContext:
  privileged: true
  capabilities:
    add:
      - SYS_ADMIN
      - SYS_RESOURCE
```

### Issue: No Profiles Received

**Check connectivity:**
```bash
# From profiler pod
kubectl exec -n observability <profiler-pod> -- nc -zv otel-collector 4317
```

**Check collector feature gate:**
```bash
kubectl get deployment -n observability otel-collector -o yaml | grep feature-gates
# Should see: --feature-gates=service.profilesSupport
```

### Issue: High Memory Usage

**Solution:** Reduce sampling frequency or adjust batching:
```yaml
config:
  samplingFrequency: 10  # Reduce from 19 Hz
  exporterInterval: "30s"  # Increase from 10s
```

---

## Production Best Practices

### 1. Resource Allocation

```yaml
# eBPF Profiler
resources:
  requests:
    cpu: 100m      # Baseline
    memory: 128Mi
  limits:
    cpu: 1000m     # Allow bursts
    memory: 512Mi

# Collector
resources:
  requests:
    cpu: 500m
    memory: 1Gi
  limits:
    cpu: 2000m
    memory: 4Gi
```

### 2. Sampling Configuration

```yaml
# Low-traffic environments
samplingFrequency: 19  # Hz (default)

# High-traffic environments  
samplingFrequency: 10  # Reduce overhead

# Deep-dive investigation
samplingFrequency: 100  # Temporarily increase
```

### 3. Data Retention

```yaml
# Pyroscope configuration
retentionDuration: 720h  # 30 days
compactionInterval: 1h
```

### 4. Monitoring the Profiler

```yaml
# Add Prometheus metrics
serviceMonitor:
  enabled: true
  interval: 30s
  labels:
    prometheus: kube-prometheus
```

---

## Next Steps

- **[Collector Configuration →](collector-config.md)** - Advanced collector setup
- **[OTTL Support →](../processing/ottl-support.md)** - Transform profiles with OTTL
- **[Use Cases →](../usecases/cpu-profiling.md)** - Analyze collected profiles

## Additional Resources

- [eBPF Profiler GitHub](https://github.com/open-telemetry/opentelemetry-ebpf-profiler)
- [Kubernetes RBAC](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)
- [eBPF Documentation](https://ebpf.io/what-is-ebpf/)
- [Grafana Pyroscope](https://grafana.com/oss/pyroscope/)