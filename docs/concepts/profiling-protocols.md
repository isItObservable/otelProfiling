# Profiling Protocols and Formats

The profiling ecosystem has evolved multiple formats and protocols over the years. Understanding these helps you choose the right tools and understand how OpenTelemetry fits in.

## Overview of Profiling Formats

```mermaid
timeline
    title Evolution of Profiling Formats
    2010 : pprof (Google)
         : Go-specific format
    2015 : JFR (Oracle)
         : Java Flight Recorder
    2018 : Collapsed Stacks
         : Brendan Gregg's format
    2020 : Parca/Pyroscope
         : Cloud-native profilers
    2024 : OTLP Profiling
         : OpenTelemetry standard
```

## Major Profiling Formats

### 1. pprof (Google Protocol Buffers)

**Origin:** Created by Google for Go profiling  
**Status:** De facto standard, widely adopted  
**Primary Language:** Go, but supports C/C++

#### Format Characteristics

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
}
```

**Key Features:**
- ✅ Compact binary format (Protocol Buffers)
- ✅ String deduplication via string_table
- ✅ Supports multiple profile types (CPU, heap, etc.)
- ✅ Rich tooling ecosystem
- ❌ Go-centric design
- ❌ Limited cross-language support

#### Supported Profile Types

| Type | Description | Go Support | Java Support |
|------|-------------|------------|--------------|
| **cpu** | CPU time per function | ✅ Native | ⚠️ Via converters |
| **heap** | Memory allocations | ✅ Native | ⚠️ Via converters |
| **allocs** | All allocations (not just live) | ✅ Native | ❌ No |
| **goroutine** | Goroutine stacks | ✅ Native | ❌ No |
| **threadcreate** | Thread creation sites | ✅ Native | ❌ No |
| **block** | Blocking operations | ✅ Native | ❌ No |
| **mutex** | Lock contention | ✅ Native | ❌ No |

#### Example: Go pprof Usage

```go
import (
    "net/http"
    _ "net/http/pprof"
)

func main() {
    // Expose pprof endpoints
    go func() {
        http.ListenAndServe("localhost:6060", nil)
    }()
    
    // Your application code
}
```

**Access profiles:**
```bash
# CPU profile
curl http://localhost:6060/debug/pprof/profile?seconds=30 > cpu.prof

# Heap profile
curl http://localhost:6060/debug/pprof/heap > heap.prof

# Visualize
go tool pprof -http=:8080 cpu.prof
```

---

### 2. JFR (Java Flight Recorder)

**Origin:** Oracle, built into JVM  
**Status:** Standard for Java profiling  
**Primary Language:** Java

#### Format Characteristics

**Binary event stream format:**
- Highly optimized for JVM
- Includes metadata chunks
- Supports event templates
- Self-describing format

**Key Features:**
- ✅ Very low overhead (<1%)
- ✅ Rich JVM-specific events
- ✅ Production-safe continuous profiling
- ✅ GC, JIT, lock events
- ❌ Java-only
- ❌ Complex format
- ❌ Requires JVM-specific tooling

#### JFR Event Types

```
Categories:
├── Java Application
│   ├── Thread events
│   ├── Lock events
│   └── Exception events
├── JVM Internals
│   ├── GC events
│   ├── JIT compilation
│   └── Class loading
├── Operating System
│   ├── CPU load
│   ├── Memory usage
│   └── Network I/O
└── Profiling
    ├── Method samples
    ├── Allocation samples
    └── Lock samples
```

#### Example: JFR Usage

```bash
# Start application with JFR
java -XX:StartFlightRecording=filename=recording.jfr,duration=60s MyApp

# Or enable at runtime
jcmd  JFR.start duration=60s filename=recording.jfr

# Convert to other formats
jfr print --json recording.jfr > recording.json
```

---

### 3. Collapsed Stacks (Brendan Gregg Format)

**Origin:** Brendan Gregg for FlameGraph visualization  
**Status:** Simple, text-based format  
**Primary Use:** Intermediate format for visualization

#### Format Characteristics

**Plain text format:**
```
main;handleRequest;processData;parseJSON 150
main;handleRequest;processData;validateInput 80
main;handleRequest;encodeResponse 45
```

Each line: `stacktrace count`

**Key Features:**
- ✅ Human-readable
- ✅ Easy to generate from any profiler
- ✅ Universal flame graph input
- ✅ Simple to parse
- ❌ No metadata
- ❌ Loss of precision
- ❌ No timestamps

#### Conversion Example

```bash
# From perf
perf script | stackcollapse-perf.pl | flamegraph.pl > flame.svg

# From pprof
go tool pprof -collapsed cpu.prof > collapsed.txt
flamegraph.pl collapsed.txt > flame.svg
```

---

### 4. Perf Script Format

**Origin:** Linux perf tool  
**Status:** Standard for Linux profiling  
**Primary Use:** System-wide profiling

#### Format Characteristics

```
command  12345 [001] 123456.789: cycles:
    ffffffffa1234567 function_name ([kernel.kallsyms])
    00007f8b12345678 main (/usr/bin/myapp)
```

**Key Features:**
- ✅ System-wide profiling
- ✅ Kernel and userspace
- ✅ Hardware counter support
- ✅ Low-level detail
- ❌ Linux-only
- ❌ Requires root/CAP_PERFMON
- ❌ Text-based, large files

---

### 5. OTLP Profiling (OpenTelemetry)

**Origin:** OpenTelemetry Profiling SIG  
**Status:** Experimental, rapidly evolving  
**Primary Use:** Unified, multi-language profiling

#### Format Characteristics

```protobuf
message ProfilesData {
  repeated ResourceProfiles resource_profiles = 1;
}

message ResourceProfiles {
  Resource resource = 1;  // Service, host, K8s metadata
  repeated ScopeProfiles scope_profiles = 2;
}

message Profile {
  bytes profile_id = 1;
  uint64 start_time_unix_nano = 2;
  repeated Sample sample = 7;
  repeated Stacktrace stacktraces = 8;  // Shared stacks
  // ... lookup tables
}
```

**Key Features:**
- ✅ Runtime-agnostic (all languages)
- ✅ Resource attribution (service, K8s pod, etc.)
- ✅ Cross-signal correlation (traces, metrics)
- ✅ Vendor-neutral
- ✅ Stacktrace sharing (space-efficient)
- ⚠️ Still experimental
- ⚠️ Limited tooling (growing)

**Detailed comparison covered in:** [pprof vs OTLP →](../comparison/pprof-vs-otlp.md)

---

## Protocol Transmission Methods

### HTTP Pull (Traditional)

**How it works:**
```
[Profiler] ← HTTP GET ← [Collector/Backend]
           → Profile data →
```

**Examples:**
- Go pprof HTTP endpoints
- Prometheus metrics scraping

**Pros:**
- ✅ Simple to implement
- ✅ Standard HTTP
- ✅ Easy debugging

**Cons:**
- ❌ Requires exposed endpoint
- ❌ Network accessibility needed
- ❌ Pull-based (not real-time)

### Push over gRPC/HTTP (Modern)

**How it works:**
```
[Profiler] → gRPC/HTTP POST → [Collector]
                            → [Backend]
```

**Examples:**
- OTLP over gRPC
- Pyroscope push API
- Grafana Agent push

**Pros:**
- ✅ Works through firewalls/NAT
- ✅ Real-time delivery
- ✅ Batching support
- ✅ Backpressure handling

**Cons:**
- ❌ More complex
- ❌ Requires backend availability

### File-Based (Legacy)

**How it works:**
```
[Profiler] → Write file → [Manual copy] → [Analyzer]
```

**Examples:**
- `cpu.prof` files
- JFR recordings
- perf.data files

**Pros:**
- ✅ Simple
- ✅ Offline analysis
- ✅ No network needed

**Cons:**
- ❌ Manual process
- ❌ Not suitable for production
- ❌ No real-time insights

---

## Format Conversion Landscape

### Conversion Matrix

| From ↓ / To → | pprof | JFR | OTLP | Collapsed | perf |
|---------------|-------|-----|------|-----------|------|
| **pprof** | - | ❌ | ✅ | ✅ | ❌ |
| **JFR** | ⚠️ | - | ✅ | ✅ | ❌ |
| **OTLP** | ✅ | ❌ | - | ✅ | ❌ |
| **Collapsed** | ❌ | ❌ | ❌ | - | ❌ |
| **perf** | ⚠️ | ❌ | ⚠️ | ✅ | - |

Legend:
- ✅ Direct conversion available
- ⚠️ Lossy conversion possible
- ❌ Not supported

### Conversion Tools

```bash
# pprof to collapsed
go tool pprof -collapsed profile.prof > collapsed.txt

# JFR to OTLP
jfr-to-otlp recording.jfr | otel-collector

# OTLP to pprof
otlp-to-pprof profile.otlp > profile.prof

# perf to collapsed
perf script | stackcollapse-perf.pl > collapsed.txt
```

---

## Protocol Comparison

### Feature Matrix

| Feature | pprof | JFR | perf | OTLP |
|---------|-------|-----|------|------|
| **Binary Format** | ✅ Protobuf | ✅ Custom | ⚠️ Text | ✅ Protobuf |
| **Compression** | ✅ Yes | ✅ Yes | ❌ No | ✅ Yes |
| **String Dedup** | ✅ Yes | ✅ Yes | ❌ No | ✅ Yes |
| **Stack Sharing** | ❌ No | ⚠️ Limited | ❌ No | ✅ Yes |
| **Metadata** | ⚠️ Limited | ✅ Rich | ⚠️ Limited | ✅ Rich |
| **Multi-Language** | ⚠️ Limited | ❌ Java only | ✅ Yes | ✅ Yes |
| **Trace Correlation** | ❌ No | ❌ No | ❌ No | ✅ Yes |
| **Resource Context** | ❌ No | ⚠️ Limited | ❌ No | ✅ Yes |
| **Overhead** | 1-5% | <1% | <2% | <1% (eBPF) |
| **Tooling Maturity** | ✅✅✅ | ✅✅ | ✅✅ | ⚠️ Growing |

---

## Choosing the Right Format

### Decision Tree

```mermaid
graph TD
    A[Need Profiling?] -->|Yes| B{Language?}
    B -->|Go only| C[Use pprof]
    B -->|Java only| D[Use JFR]
    B -->|Multiple| E{Environment?}
    E -->|Local/Dev| F[Use language-specific]
    E -->|Production/K8s| G[Use OTLP + eBPF]
    G --> H{Need correlation?}
    H -->|Yes| I[Definitely OTLP]
    H -->|No| J[OTLP or Pyroscope]
    
    style C fill:#e3f2fd
    style D fill:#fff3e0
    style G fill:#e8f5e9
    style I fill:#f3e5f5
```

### Recommendations

**For Development:**
```
Go        → pprof (native, excellent tools)
Java      → JFR (built-in, low overhead)
Python    → py-spy (sampling-based)
Node.js   → clinic.js or v8-profiler
C/C++     → perf or gprof
```

**For Production (Single Language):**
```
Go        → pprof + Pyroscope
Java      → JFR + Grafana
Python    → py-spy + Parca
Node.js   → async-profiler + custom backend
```

**For Production (Multi-Language/K8s):**
```
Any/All → eBPF Profiler + OTLP + Any Backend
```

---

## Modern Profiling Stack

### Full Stack Architecture

```
┌─────────────────────────────────────────┐
│         Applications (All Languages)     │
└───────────────┬─────────────────────────┘
                │
┌───────────────▼─────────────────────────┐
│        eBPF Profiler (DaemonSet)        │
│  - Kernel-level sampling                │
│  - Language-agnostic                    │
│  - Low overhead (<1%)                   │
└───────────────┬─────────────────────────┘
                │ OTLP/gRPC
┌───────────────▼─────────────────────────┐
│     OpenTelemetry Collector             │
│  - Receive profiles                     │
│  - Enrich with K8s metadata             │
│  - Process & transform                  │
│  - Export to backends                   │
└─────┬──────────────┬────────────────────┘
      │              │
      │              └──→ Metrics Backend
      │                   (via signal2metric)
      │
┌─────▼──────────────────────────────────┐
│     Profiling Backends                  │
│  - Grafana Pyroscope                   │
│  - Elastic APM                         │
│  - Parca                               │
│  - Custom (OTLP-compatible)            │
└────────────────────────────────────────┘
```

### Protocol Flow

```yaml
# eBPF samples application
Sample captured every 10ms → 

# Convert to OTLP format
ProfilesData {
  resource_profiles: [{
    resource: {service.name, k8s.pod.name, ...}
    scope_profiles: [{
      profiles: [{ samples: [...] }]
    }]
  }]
} →

# Transmit over wire
gRPC stream (compressed, batched) →

# Collector processes
- Enrich with metadata
- Transform with OTTL
- Extract metrics
- Export to backends →

# Storage & Visualization
- Query by service/time
- Generate flame graphs
- Correlate with traces
- Alert on anomalies
```

---

## Next Steps

- **[pprof vs OTLP Comparison →](../comparison/pprof-vs-otlp.md)** - Detailed format differences
- **[Kubernetes Setup →](../setup/kubernetes-ebpf.md)** - Deploy eBPF profiler
- **[Data Schema →](../structure/hierarchy.md)** - Understand OTLP structure

## Resources

- [pprof Format Spec](https://github.com/google/pprof/tree/main/proto)
- [JFR Documentation](https://docs.oracle.com/en/java/javase/17/jfapi/)
- [perf Examples](https://www.brendangregg.com/perf.html)
- [OTLP Profiles Spec](https://github.com/open-telemetry/opentelemetry-proto-profile)