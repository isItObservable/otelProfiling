# CPU Profiling Use Case

This page demonstrates how to use OpenTelemetry profiling data to identify and analyze CPU performance issues.

## Overview

CPU profiling helps you answer questions like:

- Which functions consume the most CPU time?
- What are the hot code paths in my application?
- How much CPU does each thread/goroutine use?
- Where should I focus optimization efforts?

## Data Structure for CPU Profiling

For CPU profiling, the key fields are:

```yaml
Sample:
  value: [1500000]  # CPU time in nanoseconds (1.5ms)
  attributes:
    function.name: "handleRequest"
    thread.id: "7"
    thread.name: "worker-3"
    runtime.name: "go"
  stacktrace_id_index: 42  # Points to the call stack
```

## Example: Analyzing CPU Usage from Real Data

Using the actual collector output from our examples, let's analyze CPU patterns.

### Step 1: Extract CPU Samples

From the OpenTelemetry Collector profile (ResourceProfiles #7):

```yaml
Profile:
  duration: 3.987865384 seconds
  samples: 16
  
Thread Activity:
  - thread_id: 249273 → 4 samples (25%)
  - thread_id: 249279 → 4 samples (25%)  
  - thread_id: 249416 → 3 samples (18.75%)
  - thread_id: 249405 → 2 samples (12.5%)
  - thread_id: 249413 → 2 samples (12.5%)
  - thread_id: 249412 → 1 sample (6.25%)
  - thread_id: 249335 → 1 sample (6.25%)
```

### Step 2: Calculate CPU Distribution

If each sample represents equal CPU time:

```python
total_samples = 16
profile_duration = 3.987865384  # seconds
sample_weight = profile_duration / total_samples  # ~0.249 seconds per sample

thread_cpu_time = {
    249273: 4 * 0.249 = 0.996 seconds (25%)
    249279: 4 * 0.249 = 0.996 seconds (25%)
    249416: 3 * 0.249 = 0.747 seconds (18.75%)
    # ... etc
}
```

### Step 3: Identify Hotspots

**Key Findings:**
- Threads 249273 and 249279 are **equally active** (25% each)
- These two threads consume **50% of total CPU time**
- Thread 249416 is the third hottest (18.75%)

**Actionable Insights:**
```
✅ Focus optimization on threads 249273 and 249279
✅ Investigate if these threads handle similar workloads
✅ Consider load balancing if one thread is overloaded
```

## Using signal2metric Connector

Extract CPU metrics from profiling data automatically:

### Configuration

```yaml
connectors:
  signaltometrics:
    profiles:
      - name: cpu.time.by.thread
        description: "CPU time consumed per thread"
        unit: ns
        sum:
          value: value_double  # The nanoseconds value
          attributes:
            - key: attributes["thread.id"]
            - key: attributes["thread.name"]
            - key: attributes["process.executable.name"]
            - key: resource.attributes["k8s.pod.name"]

service:
  pipelines:
    profiles:
      receivers: [otlp]
      exporters: [signaltometrics, otlp/profiles]
    
    metrics/from-profiles:
      receivers: [signaltometrics]
      exporters: [otlp/metrics]
```

### Resulting Metrics

This generates time-series metrics:

```
cpu.time.by.thread{
  thread_id="249273",
  thread_name="otelcol-contrib",
  process_executable_name="otelcol-contrib",
  k8s_pod_name="otel-collector-xyz"
} = 996000000  # 0.996 seconds in nanoseconds

cpu.time.by.thread{
  thread_id="249279",
  thread_name="otelcol-contrib",
  process_executable_name="otelcol-contrib", 
  k8s_pod_name="otel-collector-xyz"
} = 996000000
```

## Function-Level Analysis

With complete stacktrace data, you can drill down to individual functions.

### Example: Java Application Hotspot

From the Dynatrace Gateway Java profile (ResourceProfiles #9):

```yaml
Thread Activity:
  DiskLogDataSink (thread 1792372): 5 samples (83.3%)
  pool-CommLayer- (thread 1792316): 1 sample (16.7%)
```

**Analysis:**

```
⚠️ HOTSPOT DETECTED: DiskLogDataSink thread

Sample Distribution:
  DiskLogDataSink: ████████████████████ 5 samples (83%)
  pool-CommLayer-: ████ 1 sample (17%)

Interpretation:
  - 83% of CPU time spent in disk logging thread
  - Potential I/O bottleneck
  - Consider async logging or buffering
  - May need to investigate storage performance
```

### Extracting Function-Level Metrics

```yaml
connectors:
  signaltometrics:
    profiles:
      - name: cpu.time.by.function
        description: "CPU time per function"
        unit: ns
        sum:
          value: value_double
          attributes:
            - key: attributes["function.name"]
            - key: attributes["code.filepath"]
            - key: attributes["code.lineno"]
            - key: resource.attributes["service.name"]
```

Results in:

```
cpu.time.by.function{
  function_name="DiskLogDataSink.write",
  code_filepath="/opt/dynatrace/gateway/DiskLogDataSink.java",
  code_lineno="247",
  service_name="dynatrace-gateway"
} = 1410000000  # 1.41 seconds (83% of 1.7s duration)
```

## Multi-Runtime Comparison

Compare CPU patterns across different runtimes:

### Go Application (Kubelet)

```yaml
Profile Duration: 2.157 seconds
Samples: 5
Thread Distribution:
  - thread 10726: 3 samples (60%)
  - thread 10683: 2 samples (40%)
  
CPU Pattern: Moderate concurrency, uneven distribution
```

### Java Application (Dynatrace Gateway)

```yaml
Profile Duration: 1.696 seconds  
Samples: 6
Thread Distribution:
  - DiskLogDataSink: 5 samples (83%)
  - pool-CommLayer-: 1 sample (17%)
  
CPU Pattern: Single thread dominance, clear bottleneck
```

### Node.js Application (Next.js)

```yaml
Profile Duration: 0 seconds (instant sample)
Samples: 1
Thread Distribution:
  - main thread (16058): 1 sample (100%)
  
CPU Pattern: Single-threaded, typical for Node.js event loop
```

## Visualization Examples

### PromQL Queries for Dashboards

Once you have metrics from signal2metric:

**1. Top CPU-Consuming Threads**
```promql
topk(10, 
  rate(cpu_time_by_thread[5m])
)
```

**2. CPU Time by Service**
```promql
sum by (service_name) (
  rate(cpu_time_by_function[5m])
)
```

**3. Function Hotspots**
```promql
topk(20,
  sum by (function_name, service_name) (
    rate(cpu_time_by_function[5m])
  )
)
```

### Grafana Dashboard Panel Example

```json
{
  "targets": [
    {
      "expr": "topk(10, rate(cpu_time_by_thread[5m]))",
      "legendFormat": "{{thread_name}} ({{thread_id}})"
    }
  ],
  "title": "Top CPU-Consuming Threads",
  "type": "timeseries"
}
```

## Advanced: Call Stack Analysis

With full stacktrace data, you can build flame graphs:

### Example Stacktrace from Collector Data

```yaml
Sample:
  stacktrace_id_index: 42

Stacktrace #42:
  location_indices: [101, 102, 103]

Locations:
  101: runtime.findObject @ runtime/mheap.go:722
  102: runtime.scanblock @ runtime/mgcmark.go:1425  
  103: runtime.gcBgMarkWorker @ runtime/mgc.go:1560

Call Stack Visualization:
  gcBgMarkWorker()
    └─ scanblock()
        └─ findObject()

Interpretation:
  - This is Go's garbage collector background worker
  - Scanning memory blocks to find live objects
  - This is normal GC activity, not necessarily a problem
```

### Building a Flame Graph

You can aggregate samples by their full stack traces to create flame graphs:

```python
# Pseudo-code for flame graph generation
def build_flame_graph(samples):
    stacks = {}
    
    for sample in samples:
        stacktrace = get_stacktrace(sample.stacktrace_id)
        stack_key = tuple(stacktrace.location_indices)
        
        if stack_key not in stacks:
            stacks[stack_key] = {
                'count': 0,
                'cpu_time': 0,
                'stack': stack_key
            }
        
        stacks[stack_key]['count'] += 1
        stacks[stack_key]['cpu_time'] += sample.value[0]
    
    return stacks
```

## Best Practices

### 1. Profile Duration

!!! tip "Optimal Duration"
- **Too short (<1s)**: Not statistically significant
- **Just right (2-10s)**: Good balance of accuracy and overhead
- **Too long (>30s)**: Excessive overhead, may miss transient issues

    From our examples: The otelcol-contrib profile at **3.99 seconds** is ideal.

### 2. Sample Frequency

```yaml
# eBPF profiler configuration
sampling_frequency: 19  # Hz (samples per second)

# This means:
# - 19 samples/second per CPU
# - 4-second profile = ~76 samples per CPU
# - 8 CPUs = ~608 total samples
```

### 3. Filtering Noise

Not all CPU time is interesting. Filter out:

```yaml
processors:
  filter/profiles:
    profiles:
      exclude:
        match_type: strict
        # Exclude idle/sleep states
        attributes:
          - key: thread.name
            value: "idle"
```

### 4. Correlating with Metrics

Combine CPU profiles with metrics:

```yaml
# Prometheus alerts based on profile-derived metrics
- alert: HighCPUThread
  expr: |
    rate(cpu_time_by_thread[5m]) > 0.8
  annotations:
    summary: "Thread {{$labels.thread_id}} using excessive CPU"
    dashboard: "https://grafana/profiles?thread={{$labels.thread_id}}"
```

## Troubleshooting Common Issues

### Issue 1: Empty Values

**Problem:**
```yaml
Sample:
  values: []  # Empty!
```

**Causes:**
- eBPF profiler hasn't aggregated yet
- Profile collected at wrong stage
- Sampling frequency too low

**Solution:**
- Wait for next profile collection cycle
- Increase sampling frequency
- Check profiler configuration

### Issue 2: Single-Sample Profiles

**Problem:**
```yaml
Profile:
  duration: 0
  samples: 1
```

**Interpretation:**
- This is an **instant snapshot**, not aggregated
- Common for low-activity processes
- May need longer collection window

### Issue 3: Missing Stack Traces

**Problem:**
```yaml
Location:
  line: []  # No line information
  function_index: 0  # Unknown function
```

**Causes:**
- Binary compiled without debug symbols
- Strip tool removed symbols
- JIT-compiled code (JavaScript, Python)

**Solution:**
- Compile with `-g` flag (Go, C/C++)
- Include debug symbols in container images
- Use frame pointer-based unwinding

## Real-World Performance Investigation

### Case Study: Optimizing the Collector

Using our actual data from ResourceProfiles #7 (otelcol-contrib):

**Step 1: Identify the problem**
```
Observation: 16 samples across 7 threads in 4 seconds
Question: Why so many threads? Is this efficient?
```

**Step 2: Analyze thread distribution**
```
Finding: Two threads dominate (249273 and 249279)
Each consuming 25% of CPU time

Hypothesis: These handle the main data pipelines
```

**Step 3: Investigate with function-level data**
```yaml
# If we had function data, we'd look for:
functions_to_investigate:
  - encoding/json marshaling (JSON encoding overhead)
  - protocol buffer serialization
  - batch processing functions
  - channel operations (Go-specific)
```

**Step 4: Optimization strategies**
```
1. Batch processing: Reduce per-sample overhead
2. Zero-copy serialization: Avoid unnecessary allocations
3. Connection pooling: Reduce connection overhead
4. Parallel pipelines: Better utilize available threads
```

## Integration with Trace Correlation

Link CPU profiles to specific trace spans:

### Configuration

```yaml
# In your application instrumentation
link = Link{
    trace_id: current_span.trace_id,
    span_id: current_span.span_id
}

sample = Sample{
    value: [cpu_nanoseconds],
    link: link,
    stacktrace_id_index: stack_idx
}
```

### Query Pattern

Find profiles for slow spans:

```sql
-- Theoretical query on profile backend
SELECT 
    sample.value,
    function.name,
    span.duration
FROM 
    profiles
JOIN spans ON 
    profiles.link.trace_id = spans.trace_id AND
    profiles.link.span_id = spans.span_id
WHERE 
    spans.duration > 1000ms
ORDER BY 
    sample.value DESC
```

## Metrics Dashboard Example

### Complete Grafana Dashboard Config

```yaml
dashboard:
  title: "CPU Profiling - Service Overview"
  panels:
    - title: "CPU Time by Service"
      type: timeseries
      targets:
        - expr: |
            sum by (service_name) (
              rate(cpu_time_by_function[5m])
            )
    
    - title: "Top CPU Functions"
      type: table
      targets:
        - expr: |
            topk(20,
              sum by (function_name, service_name) (
                rate(cpu_time_by_function[5m])
              )
            )
      transformations:
        - id: sortBy
          options:
            fields: ["Value"]
            sort: "desc"
    
    - title: "Thread Activity Heatmap"
      type: heatmap
      targets:
        - expr: |
            sum by (thread_id, service_name) (
              rate(cpu_time_by_thread[5m])
            )
    
    - title: "GC vs Application Time (Go)"
      type: timeseries
      targets:
        - expr: |
            sum(rate(cpu_time_by_function{function_name=~"runtime.gc.*"}[5m]))
          legendFormat: "GC Time"
        - expr: |
            sum(rate(cpu_time_by_function{function_name!~"runtime.*"}[5m]))
          legendFormat: "Application Time"
```

## Summary

### Key Takeaways

✅ **Sample-based profiling** provides statistical view of CPU usage  
✅ **Thread/function granularity** pinpoints exact hotspots  
✅ **signal2metric connector** converts profiles to time-series metrics  
✅ **Trace correlation** links performance to specific requests  
✅ **Multi-runtime support** enables organization-wide profiling

### Next Steps

- **[Memory profiling →](memory-analysis.md)** - Analyze memory allocations and leaks
- **[Trace correlation →](trace-correlation.md)** - Link profiles to distributed traces
- **[Field reference →](../reference/fields.md)** - Complete field documentation

### Additional Resources

- [eBPF Profiler Documentation](https://github.com/open-telemetry/opentelemetry-ebpf-profiler)
- [signal2metric Connector](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/connector/signaltometricconnector)
- [Grafana Pyroscope](https://grafana.com/oss/pyroscope/) - Profile visualization
- [pprof User Guide](https://github.com/google/pprof/tree/main/doc) - Understanding profiling concepts