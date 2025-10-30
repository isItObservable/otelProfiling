# pprof vs OTLP Profiling: Complete Comparison

This page explains the key differences between Google's pprof format and OpenTelemetry's OTLP profiling format.

## Quick Summary

| Aspect | pprof | OTLP Profiling |
|--------|-------|----------------|
| **Origin** | Google (Go-focused) | OpenTelemetry (multi-language) |
| **Status** | Stable, widely adopted | Experimental, evolving |
| **Primary Use** | Go, C++ profiling | All languages via unified format |
| **Resource Context** | ❌ Not present | ✅ Full resource attributes |
| **Cross-Signal** | ❌ No trace correlation | ✅ Links to traces/metrics/logs |
| **Vendor Support** | Excellent | Growing (Grafana, Elastic, Parca) |

---

## Historical Context

### How pprof Started

pprof was created by Google for profiling Go applications. It became the de facto standard because:

- ✅ Built into Go runtime (`runtime/pprof`)
- ✅ Efficient wire format
- ✅ Excellent visualization tools
- ✅ CPU, memory, goroutine profiling

### Why OpenTelemetry Created OTLP Profiling

OpenTelemetry needed a profiling format that:

1. **Works across languages**: Go, Java, Python, .NET, Node.js, Rust, etc.
2. **Integrates with other signals**: Correlate profiles with traces and metrics
3. **Standardizes metadata**: Consistent resource and scope attribution
4. **Enables cross-vendor portability**: Write once, visualize anywhere

!!! quote "Design Philosophy"
"pprof is great for Go, but OpenTelemetry needed a format that puts **observability correlation first** and **supports all runtimes equally**."

---

## Structural Differences

### Top-Level Structure

=== "pprof"
```protobuf
message Profile {
  repeated ValueType sample_type = 1;
  repeated Sample sample = 2;
  repeated Mapping mapping = 3;
  repeated Location location = 4;
  repeated Function function = 5;
  repeated string string_table = 6;
  int64 time_nanos = 9;
  int64 duration_nanos = 10;
  repeated Label comment = 13;
}
```

=== "OTLP Profiling"
```protobuf
message ProfilesData {
repeated ResourceProfiles resource_profiles = 1;
}

    message ResourceProfiles {
      Resource resource = 1;  // NEW: Service/host context
      repeated ScopeProfiles scope_profiles = 2;  // NEW: Profiler info
      string schema_url = 3;
    }
    
    message ScopeProfiles {
      InstrumentationScope scope = 1;  // NEW: Which profiler
      repeated Profile profiles = 2;  // pprof-like profile
      string schema_url = 3;
    }
    
    message Profile {
      bytes profile_id = 1;  // NEW: Unique ID
      uint64 start_time_unix_nano = 2;  // Changed from time_nanos
      uint64 end_time_unix_nano = 3;  // Changed from duration_nanos
      
      // pprof-compatible core
      repeated Sample sample = 7;
      repeated Stacktrace stacktraces = 8;  // NEW: Shared stacks
      repeated Mapping mapping = 9;
      repeated Location location = 10;
      repeated Function function = 11;
      repeated string string_table = 13;
    }
    ```

### Key Additions in OTLP

#### 1. Resource Context (NEW)

**Not in pprof:**
```
# pprof has no concept of "where" the profile came from
```

**OTLP adds:**
```yaml
Resource:
  service.name: "my-api"
  service.version: "1.2.3"
  host.name: "worker-42"
  k8s.namespace.name: "production"
  k8s.pod.name: "my-api-7d8f9-xyz"
  cloud.provider: "aws"
  cloud.region: "us-east-1"
```

**Why it matters:** You can now query "show me profiles from production pods in us-east-1" without custom tagging.

#### 2. Instrumentation Scope (NEW)

**Not in pprof:**
```
# No way to know which profiler created the data
```

**OTLP adds:**
```yaml
InstrumentationScope:
  name: "go.opentelemetry.io/ebpf-profiler"
  version: "1.0.0"
```

**Why it matters:** Helps debug issues ("was this eBPF or runtime profiling?") and track profiler versions.

#### 3. Profile ID (NEW)

**Not in pprof:**
```
# No standard way to uniquely identify a profile
```

**OTLP adds:**
```protobuf
bytes profile_id = 1;  // 16-byte UUID
```

**Why it matters:** Enables deduplication, caching, and referencing specific profiles in queries.

#### 4. Stacktrace Sharing (NEW)

**pprof approach:**
```protobuf
message Sample {
  repeated uint64 location_id = 1;  // Each sample has full stack
}
```

**OTLP approach:**
```protobuf
message Sample {
  uint32 stacktrace_id_index = 1;  // Reference shared Stacktrace
}

message Stacktrace {
  repeated uint32 location_index = 1;  // Stored once, reused
}
```

**Why it matters:** Dramatically reduces data size when many samples share the same call stack (common in real workloads).

#### 5. Trace Correlation (NEW)

**Not in pprof:**
```
# Can't link profiles to distributed traces
```

**OTLP adds:**
```protobuf
message Link {
  bytes trace_id = 1;
  bytes span_id = 2;
}

message Sample {
  Link link = 4;  // Connect to trace span
}
```

**Why it matters:** See code-level performance for slow trace spans.

---

## Sample Structure Comparison

### pprof Sample

```protobuf
message Sample {
  repeated uint64 location_id = 1;  // Call stack (duplicated)
  repeated int64 value = 2;         // Measurements
  repeated Label label = 3;         // Metadata
}

message Label {
  uint32 key = 1;    // string_table index
  uint32 str = 2;    // string_table index (string value)
  int64 num = 3;     // numeric value
}
```

### OTLP Sample

```protobuf
message Sample {
  uint32 stacktrace_id_index = 1;       // Reference to shared stack
  repeated int64 value = 2;             // Measurements (same as pprof)
  repeated uint32 attribute_indices = 3; // Reference to shared attributes
  Link link = 4;                        // NEW: Trace correlation
  repeated uint64 timestamps_unix_nano = 5;
}
```

**Key differences:**

| Feature | pprof | OTLP |
|---------|-------|------|
| Call stack | Repeated per sample | Shared via index |
| Attributes | Per-sample labels | Shared AttributeSets |
| Trace link | Not supported | Link to trace_id/span_id |
| Timestamps | Single profile time | Per-sample timestamps |

---

## Attribute Handling

### pprof Labels (Old Way)

```go
// Go code with pprof labels
pprof.Do(ctx, pprof.Labels(
    "endpoint", "/api/users",
    "method", "GET",
), func(ctx context.Context) {
    // ... profiled code ...
})
```

**Problems:**
- ❌ No standardization (everyone uses different keys)
- ❌ No type safety (everything is string or int64)
- ❌ Limited to Go's label API
- ❌ No deduplication (repeated across samples)

### OTLP Attributes (New Way)

```yaml
# Standardized semantic conventions
attributes:
  http.request.method: "GET"
  http.route: "/api/users"
  function.name: "handleRequest"
  thread.id: "7"
  thread.name: "worker-3"
  runtime.name: "go"
```

**Benefits:**
- ✅ Semantic conventions (standard keys)
- ✅ Type-safe (KeyValue with multiple types)
- ✅ Works across all languages
- ✅ Deduplicated via AttributeSets
- ✅ Consistent with traces/metrics/logs

---

## Data Size Comparison

### Example: 1000 Samples with Shared Call Stacks

#### pprof Format

```
Sample #1: location_ids=[101, 102, 103, 104]  (16 bytes)
Sample #2: location_ids=[101, 102, 103, 104]  (16 bytes)
Sample #3: location_ids=[101, 102, 103, 104]  (16 bytes)
...
Sample #1000: location_ids=[101, 102, 103, 104]  (16 bytes)

Total for stacks: 1000 samples × 16 bytes = 16,000 bytes
```

#### OTLP Format

```
Stacktrace #42: location_indices=[101, 102, 103, 104]  (16 bytes, stored once)

Sample #1: stacktrace_id_index=42  (4 bytes)
Sample #2: stacktrace_id_index=42  (4 bytes)
Sample #3: stacktrace_id_index=42  (4 bytes)
...
Sample #1000: stacktrace_id_index=42  (4 bytes)

Total for stacks: 16 + (1000 × 4) = 4,016 bytes
```

**Savings: 75% reduction** when stacks are shared!

---

## Compatibility

### Can OTLP Read pprof?

**Yes, with conversion:**

```yaml
# OTLP Profile includes original_payload field
message Profile {
  bytes original_payload = 6;  // Can store original pprof
  // ... OTLP fields ...
}
```

This allows:
- ✅ Reading existing pprof files
- ✅ Preserving original data
- ✅ Gradual migration

### Can pprof Read OTLP?

**No, not directly:**

OTLP is **not backward compatible** with pprof due to:
- Stacktrace sharing (pprof doesn't understand stacktrace_id_index)
- Resource/Scope wrappers
- New attribute format

**Conversion needed:** OTLP → pprof converter can flatten the structure.

---

## Visualization Tools

### pprof Tools

```bash
# Go built-in tool
go tool pprof cpu.prof

# Web interface
go tool pprof -http=:8080 cpu.prof

# Flame graph
go tool pprof -flame cpu.prof
```

**Supported by:**
- ✅ Go toolchain
- ✅ Google pprof
- ✅ Grafana Pyroscope (pprof input)
- ✅ Parca (pprof input)

### OTLP Profiling Tools

```yaml
# OpenTelemetry Collector
receivers:
  otlp:
    protocols:
      grpc: {}

exporters:
  otlp/pyroscope:
    endpoint: pyroscope:4317
```

**Supported by:**
- ✅ Grafana Pyroscope (OTLP input, v1.0+)
- ✅ Elastic APM (OTLP profiles)
- ✅ Parca (OTLP support)
- ✅ Coroot (OTLP profiles)

---

## Migration Path

### For Go Applications

**Current: Using Go pprof**
```go
import _ "net/http/pprof"

http.ListenAndServe(":6060", nil)
```

**Future: Using OTLP Profiling**
```go
import "go.opentelemetry.io/contrib/profiling"

profiler := profiling.NewProfiler(
    profiling.WithExporter(otlpExporter),
    profiling.WithResource(resource),
)
profiler.Start()
```

**Hybrid Approach (recommended):**
```go
// Keep pprof for local debugging
import _ "net/http/pprof"

// Add OTLP for production observability
import "go.opentelemetry.io/contrib/profiling"
```

### For Java Applications

**Current: JFR**
```bash
java -XX:StartFlightRecording=filename=recording.jfr MyApp
```

**Future: OTLP via eBPF**
```yaml
# Deploy eBPF profiler as DaemonSet
# Automatically profiles all Java processes
# No application changes needed!
```

---

## When to Use Each

### Use pprof When:

✅ You're working exclusively with Go  
✅ You need mature, battle-tested tools  
✅ You're doing local development/debugging  
✅ Your infrastructure doesn't support OTLP yet  
✅ You need the richest Go-specific features

### Use OTLP Profiling When:

✅ You have multi-language services  
✅ You want unified observability (traces + metrics + profiles)  
✅ You need cross-vendor portability  
✅ You want standardized metadata (K8s, cloud)  
✅ You're building for the future

---

## Real-World Example: Format Conversion

Given this pprof sample:

```protobuf
Sample {
  location_id: [101, 102, 103]
  value: [1500000]  # CPU nanoseconds
  label: [
    {key: "function", str: "handleRequest"},
    {key: "thread_id", num: 7}
  ]
}
```

Converts to OTLP:

```yaml
Profile:
  stacktraces:
    - id: 42
      location_indices: [101, 102, 103]  # Stored once
  
  attribute_table:
    - id: 10
      attributes:
        - key: "function.name"
          value: "handleRequest"
        - key: "thread.id"
          value: 7

Sample:
  stacktrace_id_index: 42  # Reference
  value: [1500000]
  attribute_indices: [10]  # Reference
```

---

## Summary

### pprof Strengths

- 🏆 Mature, proven format
- 🏆 Excellent Go integration
- 🏆 Rich tooling ecosystem
- 🏆 Compact for single-runtime use

### OTLP Profiling Strengths

- 🚀 Multi-runtime support
- 🚀 Cross-signal correlation
- 🚀 Standardized metadata
- 🚀 Future-proof extensibility
- 🚀 Vendor-neutral

### The Future

!!! success "Best of Both Worlds"
OTLP profiling **builds on pprof's success** while extending it for modern, polyglot, cloud-native environments. You don't have to choose—use pprof for local development and OTLP for production observability!

---

## Additional Resources

- [pprof Format Specification](https://github.com/google/pprof/tree/main/proto)
- [OTEP 0239 - OTLP Profiles](https://github.com/open-telemetry/oteps/blob/main/text/profiles/0239-profiles-data-model.md)
- [Profiling SIG](https://github.com/open-telemetry/community/blob/main/projects/profiling.md)
- [pprof to OTLP Converter](https://github.com/open-telemetry/opentelemetry-collector-contrib)

## Next Steps

- [View real examples →](../examples/debug-output.md)
- [CPU profiling use case →](../usecases/cpu-profiling.md)
- [Data structure reference →](../structure/hierarchy.md)