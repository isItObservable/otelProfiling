# What is Profiling?

Profiling is a dynamic program analysis technique that measures the behavior and performance of your application at runtime. It answers the critical question: **"What is my code actually doing?"**

## Understanding Profiling

### The Core Concept

Unlike logs (discrete events) or metrics (aggregated measurements), profiling provides **statistical sampling** of your application's execution:

```mermaid
graph LR
    A[Running Application] -->|Sample Every 10ms| B[Profiler]
    B -->|Record| C[Stack Trace]
    C -->|Aggregate| D[Profile Data]
    D -->|Visualize| E[Flame Graph]
    
    style A fill:#e3f2fd
    style B fill:#fff3e0
    style D fill:#f3e5f5
    style E fill:#e8f5e9
```

### What Profiling Tells You

| Question | Profiling Answer |
|----------|------------------|
| **Where does my app spend time?** | CPU profile shows function-level time distribution |
| **Why is memory growing?** | Heap profile shows allocation hotspots |
| **What's blocking my threads?** | Contention profile shows lock waiting |
| **Which functions are most called?** | Sample counts show call frequency |
| **What's the call stack?** | Stack traces show execution paths |

## Types of Profiling

### 1. CPU Profiling

**What it measures:** CPU time spent in each function

**Use cases:**
- ✅ Identifying performance bottlenecks
- ✅ Finding inefficient algorithms
- ✅ Optimizing hot paths
- ✅ Reducing latency

**Example output:**
```
Function                    CPU Time    % Total
----------------------------------------
handleRequest()             1.5s        45%
processData()               800ms       24%
encodeJSON()                600ms       18%
validateInput()             400ms       12%
```

### 2. Memory/Heap Profiling

**What it measures:** Memory allocations and their locations

**Use cases:**
- ✅ Finding memory leaks
- ✅ Reducing memory footprint
- ✅ Optimizing garbage collection
- ✅ Understanding object lifecycle

**Example output:**
```
Function                    Allocated   % Total
----------------------------------------
createUserObject()          25 MB       35%
parseRequest()              18 MB       25%
buildResponse()             15 MB       21%
cacheResults()              10 MB       14%
```

### 3. Goroutine/Thread Profiling

**What it measures:** Number and state of concurrent execution units

**Use cases:**
- ✅ Detecting goroutine leaks
- ✅ Understanding concurrency patterns
- ✅ Finding deadlocks
- ✅ Optimizing thread pools

### 4. Contention/Lock Profiling

**What it measures:** Time spent waiting for locks/mutexes

**Use cases:**
- ✅ Identifying synchronization bottlenecks
- ✅ Reducing lock contention
- ✅ Improving parallel performance
- ✅ Finding race conditions

### 5. I/O Profiling

**What it measures:** Time spent in I/O operations

**Use cases:**
- ✅ Database query optimization
- ✅ Network latency analysis
- ✅ File system bottlenecks
- ✅ API call timing

### 6. Energy Profiling (Emerging)

**What it measures:** Energy consumption per code path

**Use cases:**
- ✅ Reducing cloud costs
- ✅ Improving sustainability
- ✅ Optimizing mobile battery life
- ✅ Green cloud engineering

## Profiling vs Other Observability Signals

### Comparison Matrix

| Signal | Granularity | Volume | Use Case | Example |
|--------|-------------|--------|----------|---------|
| **Logs** | Event-level | High | "What happened?" | `ERROR: Connection timeout` |
| **Metrics** | Aggregated | Low | "How much/how many?" | `requests_total{status="200"} = 1000` |
| **Traces** | Request-level | Medium | "Where did time go?" | Span: `database_query took 250ms` |
| **Profiles** | Code-level | Medium | "Why is it slow?" | Function: `parseJSON() used 45% CPU` |

### The Power of Combination

```mermaid
graph TD
    A[Metrics Show Problem] -->|requests_latency_p99 = 2s| B[Traces Isolate Request]
    B -->|trace_id: abc123| C[Spans Narrow to Service]
    C -->|span: database_query| D[Profiles Find Root Cause]
    D -->|Function: buildComplexQuery| E[Code Fix]
    
    style A fill:#ffebee
    style B fill:#fff3e0
    style C fill:#e3f2fd
    style D fill:#f3e5f5
    style E fill:#e8f5e9
```

**Example workflow:**
1. **Metric alert**: P99 latency spike to 2 seconds
2. **Trace investigation**: Find slow request with trace_id
3. **Span analysis**: Database query span takes 1.8s
4. **Profile correlation**: `buildComplexQuery()` function uses 90% of query time
5. **Solution**: Optimize query construction algorithm

## Sampling vs Instrumentation

### Sampling-Based Profiling (Recommended)

**How it works:**
- Interrupt application periodically (e.g., every 10ms)
- Record current stack trace
- Resume execution
- Aggregate samples statistically

**Pros:**
- ✅ Very low overhead (<5%)
- ✅ No code changes required
- ✅ Can profile production
- ✅ Catches unexpected hotspots

**Cons:**
- ❌ Statistical, not exact
- ❌ May miss short-lived functions
- ❌ Requires sufficient samples

**Examples:** eBPF profilers, Go pprof, async-profiler (Java)

### Instrumentation-Based Profiling

**How it works:**
- Insert timing code at every function entry/exit
- Record exact timings
- Aggregate results

**Pros:**
- ✅ Exact measurements
- ✅ Catches all executions
- ✅ Detailed timing

**Cons:**
- ❌ High overhead (20-200%)
- ❌ Requires code changes or recompilation
- ❌ Not suitable for production
- ❌ Alters program behavior

**Examples:** Instrumentation profilers, some APM agents

## Continuous vs On-Demand Profiling

### On-Demand Profiling (Traditional)

```bash
# Developer manually captures profile
go tool pprof http://localhost:6060/debug/pprof/profile?seconds=30
```

**Characteristics:**
- Manual triggering
- Short duration (30-60 seconds)
- Development/staging environments
- Deep dive investigation

**Limitations:**
- ❌ Misses production issues
- ❌ Can't reproduce intermittent problems
- ❌ No historical data
- ❌ Requires manual intervention

### Continuous Profiling (Modern)

```yaml
# Profiler runs 24/7 in production
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: ebpf-profiler
spec:
  template:
    spec:
      containers:
      - name: profiler
        image: otel/opentelemetry-ebpf-profiler:latest
        # Profiles all pods continuously
```

**Characteristics:**
- Always-on, automatic
- Production environments
- Historical data retention
- Query past performance

**Benefits:**
- ✅ Catch intermittent issues
- ✅ Before/after comparisons
- ✅ Trend analysis
- ✅ No manual intervention

## How Profiling Works: Technical Deep Dive

### Sampling Process

```
Time →
│
├─ 0ms    Application running: handleRequest() → validateInput()
├─ 10ms   [SAMPLE] Stack: handleRequest → validateInput → checkEmail
├─ 20ms   Application running: processData() → parseJSON()
├─ 30ms   [SAMPLE] Stack: handleRequest → processData → parseJSON
├─ 40ms   Application running: processData() → parseJSON()
├─ 50ms   [SAMPLE] Stack: handleRequest → processData → parseJSON
├─ 60ms   Application running: encodeResponse()
└─ 70ms   [SAMPLE] Stack: handleRequest → encodeResponse → marshal
```

**Aggregated result:**
```
handleRequest → processData → parseJSON: 2 samples (50%)
handleRequest → encodeResponse → marshal: 1 sample (25%)
handleRequest → validateInput → checkEmail: 1 sample (25%)
```

### Stack Unwinding

**Challenge:** How to capture the call stack?

**Solutions:**

1. **Frame Pointer Unwinding** (Fast)
    - Traverse frame pointers
    - Low overhead
    - Requires compilation with `-fno-omit-frame-pointer`

2. **DWARF Unwinding** (Accurate)
    - Use debug information
    - Works without frame pointers
    - Higher overhead

3. **eBPF Unwinding** (Kernel-level)
    - Kernel does the unwinding
    - Minimal application overhead
    - Supports all languages

## Performance Impact

### Overhead Comparison

| Profiler Type | Overhead | Production Safe? |
|---------------|----------|------------------|
| eBPF (sampling) | <1% | ✅ Yes |
| Go pprof CPU | 1-5% | ✅ Yes |
| Go pprof Heap | 5-10% | ⚠️ Depends |
| Java async-profiler | 1-3% | ✅ Yes |
| Instrumentation | 20-200% | ❌ No |

### Best Practices for Production

```yaml
# Recommended sampling rates
cpu_sampling_frequency: 19 Hz    # Every ~52ms
heap_sampling_interval: 512 KB   # Every 512KB allocated
```

**Guidelines:**
- ✅ Use sampling-based profilers
- ✅ Keep overhead < 5%
- ✅ Profile continuously at low rate
- ✅ Increase rate temporarily for deep dives
- ❌ Don't use instrumentation in production
- ❌ Don't profile 100% of requests

## Why OpenTelemetry Profiling Matters

### The Problem Before OTLP Profiling

```
Service A (Go)     → Go pprof    → Grafana Pyroscope
Service B (Java)   → JFR         → Custom Exporter
Service C (Python) → py-spy      → Parca
Service D (Node)   → v8-profiler → Different Backend
```

**Issues:**
- ❌ Fragmented tooling per language
- ❌ No unified view across services
- ❌ Can't correlate with traces/metrics
- ❌ Vendor lock-in

### The Solution: OTLP Profiling

```
Service A (Go)     ┐
Service B (Java)   ├─→ eBPF Profiler → OTLP → Any Backend
Service C (Python) │
Service D (Node)   ┘
```

**Benefits:**
- ✅ Single profiler for all languages
- ✅ Unified OTLP format
- ✅ Correlated with traces and metrics
- ✅ Vendor-neutral

## Real-World Use Cases

### Case 1: Latency Regression

**Scenario:** P99 latency increased from 200ms to 800ms after deployment

**Investigation:**
1. Metrics showed the spike
2. Traces identified slow requests
3. **Profiles revealed**: New JSON serialization library was 4x slower
4. **Fix**: Reverted to previous library

**Result:** Latency back to 200ms

### Case 2: Memory Leak

**Scenario:** Pods restarting every 6 hours due to OOM

**Investigation:**
1. Metrics showed memory growth
2. **Heap profile revealed**: Cache not evicting old entries
3. **Root cause**: Missing TTL configuration

**Result:** Pods running stable for weeks

### Case 3: Cost Optimization

**Scenario:** High cloud costs for low-traffic service

**Investigation:**
1. **CPU profile showed**: 60% time in unused logging serialization
2. **Memory profile showed**: 40% allocated for debug info

**Result:** Reduced instance size by 50%, saved $2000/month

## Getting Started with Profiling

### Quick Start Checklist

- [ ] Choose profiler: eBPF (multi-language) or runtime-specific
- [ ] Deploy in staging first
- [ ] Enable CPU and memory profiling
- [ ] Set up visualization (Grafana, Parca, etc.)
- [ ] Establish baseline profiles
- [ ] Set up alerts for anomalies
- [ ] Document profiling process for team

### Next Steps

Now that you understand what profiling is, explore:

- **[Profiling Protocols →](profiling-protocols.md)** - Different profiling formats and protocols
- **[pprof vs OTLP →](../comparison/pprof-vs-otlp.md)** - Understanding format differences
- **[Kubernetes Setup →](../setup/kubernetes-ebpf.md)** - Deploy profiling in your cluster

## Additional Resources

- [Brendan Gregg's Flame Graphs](http://www.brendangregg.com/flamegraphs.html)
- [Google's Continuous Profiling](https://research.google/pubs/pub36575/)
- [CNCF Profiling Best Practices](https://www.cncf.io/)
- [OpenTelemetry Profiling Vision](https://github.com/open-telemetry/oteps/blob/main/text/profiles/0212-profiling-vision.md)