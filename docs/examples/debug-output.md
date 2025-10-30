# Real Debug Output Examples

This page shows **actual profiling data** from an OpenTelemetry Collector using the debug exporter. The data comes from a Kubernetes cluster running multiple workloads with the eBPF profiler.

## Overview of Collected Data

The debug output shows profiles from **10 different ResourceProfiles**, representing various containers running on a Kubernetes node:

| Resource # | Container/Process | Language/Runtime | Samples |
|------------|------------------|------------------|---------|
| 0 | runc | Native | 1 |
| 1 | speaker | Native | 1 |
| 2 | kubelet | Go | 5 |
| 3 | locust | Python 3.12 | 1 |
| 4 | next-server | Node.js | 1 |
| 5 | dotnet | .NET | 1 |
| 6 | python | Python 3.12 | 2 |
| 7 | otelcol-contrib | Go | 16 |
| 8 | controller | Go | 2 |
| 9 | java (Dynatrace Gateway) | Java | 6 |

## Example 1: Simple Single-Sample Profile (Node.js)

This example shows a minimal profile from a Next.js server application.

=== "Structure"
```yaml
ResourceProfiles #4
└── Resource:
├── container.id: containerd://e44a3916c926675f...
├── host.name: observable-profile-workers-4mzz5-l7jts
├── os.type: linux
└── k8s.node.name: observable-profile-workers-4mzz5-l7jts

    └── ScopeProfiles #0:
        ├── Scope:
        │   └── name: go.opentelemetry.io/ebpf-profiler
        │
        └── Profile #0:
            ├── start_time: 2025-10-20 06:55:19.616030105 +0000 UTC
            ├── duration: 1970-01-01 00:00:00 +0000 UTC
            │
            └── Sample #0:
                ├── Values: []
                └── Attributes:
                    ├── thread.name: "next-server (v1"
                    ├── process.executable.name: "node"
                    ├── process.executable.path: "/usr/local/bin/node"
                    ├── process.pid: 16058
                    └── thread.id: 16058
    ```

=== "Debug Output"
```
ResourceProfiles #4
Resource SchemaURL: https://opentelemetry.io/schemas/1.34.0
Resource attributes:
     -> container.id: Str(containerd://e44a3916c926675f3758ec01693bb52a27e08c1dc7f6ae8a6f6f86b3de436c8c)
     -> host.name: Str(observable-profile-workers-4mzz5-l7jts)
     -> os.type: Str(linux)
     -> k8s.node.name: Str(observable-profile-workers-4mzz5-l7jts)
ScopeProfiles #0
ScopeProfiles SchemaURL: https://opentelemetry.io/schemas/1.34.0
InstrumentationScope go.opentelemetry.io/ebpf-profiler 
Profile #0
    Profile ID     : 
    Start time     : 2025-10-20 06:55:19.616030105 +0000 UTC
    Duration       : 1970-01-01 00:00:00 +0000 UTC
    Dropped attributes count: 0
    Sample #0
        Values: []
        Attributes:
             -> thread.name: next-server (v1
             -> process.executable.name: node
             -> process.executable.path: /usr/local/bin/node
             -> process.pid: %!s(int64=16058)
             -> thread.id: %!s(int64=16058)
```

### Key Observations

!!! info "Empty Values"
Notice `Values: []` is empty. This is common in eBPF profiles where samples are collected but values haven't been aggregated yet. In production, you'd see values like `[1500000]` representing CPU nanoseconds.

!!! note "Single Thread"
The `thread.id` matches `process.pid`, indicating this is the main thread of the Node.js process.

---

## Example 2: Multi-Sample Profile (Kubelet - Go Application)

This shows multiple samples from the same profile, representing different threads in the kubelet process.

=== "Structure"
```yaml
ResourceProfiles #2
└── Resource:
├── container.id: containerd://
├── host.name: observable-profile-workers-4mzz5-l7jts
├── os.type: linux
└── k8s.node.name: observable-profile-workers-4mzz5-l7jts

    └── ScopeProfiles #0:
        └── Profile #0:
            ├── start_time: 2025-10-20 06:55:17.814337858 +0000 UTC
            ├── duration: 1970-01-01 00:00:02.15786966 +0000 UTC  # 2.15 seconds!
            │
            ├── Sample #0:
            │   └── Attributes:
            │       ├── thread.name: "kubelet"
            │       ├── process.pid: 2472
            │       └── thread.id: 10683
            │
            ├── Sample #1:
            │   └── Attributes:
            │       ├── thread.name: "kubelet"
            │       ├── process.pid: 2472
            │       └── thread.id: 10726  # Different thread!
            │
            ├── Sample #2:
            │   └── Attributes:
            │       ├── thread.id: 10726  # Same thread as Sample #1
            │
            ├── Sample #3:
            │   └── Attributes:
            │       ├── thread.id: 10683  # Same thread as Sample #0
            │
            └── Sample #4:
                └── Attributes:
                    └── thread.id: 10726  # Third sample from this thread
    ```

=== "Debug Output"
```
ResourceProfiles #2
Resource SchemaURL: https://opentelemetry.io/schemas/1.34.0
Resource attributes:
     -> container.id: Str(containerd://)
     -> host.name: Str(observable-profile-workers-4mzz5-l7jts)
     -> os.type: Str(linux)
     -> k8s.node.name: Str(observable-profile-workers-4mzz5-l7jts)
ScopeProfiles #0
ScopeProfiles SchemaURL: https://opentelemetry.io/schemas/1.34.0
InstrumentationScope go.opentelemetry.io/ebpf-profiler 
Profile #0
    Profile ID     : 
    Start time     : 2025-10-20 06:55:17.814337858 +0000 UTC
    Duration       : 1970-01-01 00:00:02.15786966 +0000 UTC
    Dropped attributes count: 0
    Sample #0
        Values: []
        Attributes:
             -> thread.name: kubelet
             -> process.executable.name: kubelet
             -> process.executable.path: /usr/bin/kubelet
             -> process.pid: %!s(int64=2472)
             -> thread.id: %!s(int64=10683)
    Sample #1
        Values: []
        Attributes:
             -> thread.name: kubelet
             -> process.executable.name: kubelet
             -> process.executable.path: /usr/bin/kubelet
             -> process.pid: %!s(int64=2472)
             -> thread.id: %!s(int64=10726)
    Sample #2
        Values: []
        Attributes:
             -> thread.name: kubelet
             -> process.executable.name: kubelet
             -> process.executable.path: /usr/bin/kubelet
             -> process.pid: %!s(int64=2472)
             -> thread.id: %!s(int64=10726)
    Sample #3
        Values: []
        Attributes:
             -> thread.name: kubelet
             -> process.executable.name: kubelet
             -> process.executable.path: /usr/bin/kubelet
             -> process.pid: %!s(int64=2472)
             -> thread.id: %!s(int64=10683)
    Sample #4
        Values: []
        Attributes:
             -> thread.name: kubelet
             -> process.executable.name: kubelet
             -> process.executable.path: /usr/bin/kubelet
             -> process.pid: %!s(int64=2472)
             -> thread.id: %!s(int64=10726)
```

### Key Observations

!!! success "Multi-Thread Profiling"
This profile captures activity from **2 different threads** (10683 and 10726) in the same process (PID 2472). This is typical for Go applications with goroutines.

!!! info "Profile Duration"
The duration is **2.15 seconds**, indicating this profile aggregated samples over that time period. Longer durations capture more representative behavior.

!!! tip "Thread Activity Frequency"
- Thread 10726: 3 samples (60%)
- Thread 10683: 2 samples (40%)

    This suggests thread 10726 was more active during the profiling period.

---

## Example 3: High-Activity Profile (OpenTelemetry Collector)

The most interesting example: the OpenTelemetry Collector profiling itself! This shows 16 samples across multiple threads.

=== "Summary"
```yaml
ResourceProfiles #7
└── Resource:
├── container.id: containerd://6048ee72e7240a76...
└── Process: otelcol-contrib (PID 249235)

    └── Profile #0:
        ├── start_time: 2025-10-20 06:55:16.721186604
        ├── duration: 3.987865384 seconds  # Nearly 4 seconds!
        ├── Total Samples: 16
        │
        └── Thread Activity Breakdown:
            ├── Thread 249273: 4 samples (25%)
            ├── Thread 249279: 4 samples (25%)
            ├── Thread 249405: 2 samples (12.5%)
            ├── Thread 249413: 2 samples (12.5%)
            ├── Thread 249416: 3 samples (18.75%)
            ├── Thread 249412: 1 sample (6.25%)
            └── Thread 249335: 1 sample (6.25%)
    ```

=== "Thread Activity Chart"
```
Thread Activity Distribution

    249273  ████████████ 4 samples (25%)
    249279  ████████████ 4 samples (25%)
    249416  █████████ 3 samples (18.75%)
    249405  ██████ 2 samples (12.5%)
    249413  ██████ 2 samples (12.5%)
    249412  ███ 1 sample (6.25%)
    249335  ███ 1 sample (6.25%)
    ```

=== "Full Debug Output"
```
ResourceProfiles #7
Resource SchemaURL: https://opentelemetry.io/schemas/1.34.0
Resource attributes:
     -> container.id: Str(containerd://6048ee72e7240a76be4b699f765b905453fe3a5f7fad9137fc04846eef1a0d79)
     -> host.name: Str(observable-profile-workers-4mzz5-l7jts)
     -> os.type: Str(linux)
     -> k8s.node.name: Str(observable-profile-workers-4mzz5-l7jts)
ScopeProfiles #0
ScopeProfiles SchemaURL: https://opentelemetry.io/schemas/1.34.0
InstrumentationScope go.opentelemetry.io/ebpf-profiler 
Profile #0
    Profile ID     : 
    Start time     : 2025-10-20 06:55:16.721186604 +0000 UTC
    Duration       : 1970-01-01 00:00:03.987865384 +0000 UTC
    Dropped attributes count: 0
    Sample #0
        Values: []
        Attributes:
             -> thread.name: otelcol-contrib
             -> process.executable.name: otelcol-contrib
             -> process.executable.path: /otelcol-contrib
             -> process.pid: %!s(int64=249235)
             -> thread.id: %!s(int64=249405)
    Sample #1
        Values: []
        Attributes:
             -> thread.name: otelcol-contrib
             -> process.executable.name: otelcol-contrib
             -> process.executable.path: /otelcol-contrib
             -> process.pid: %!s(int64=249235)
             -> thread.id: %!s(int64=249412)
    [... 14 more samples ...]
```

### Analysis: What Can We Learn?

!!! example "Concurrency Patterns"
The OpenTelemetry Collector is highly concurrent, with **7 different threads** active during a 4-second window. Threads 249273 and 249279 dominate CPU usage (50% combined), suggesting they handle the main data processing workload.

!!! tip "Profiling the Profiler"
This is a great example of **meta-observability**: the collector is profiling its own performance! This helps identify bottlenecks in the telemetry pipeline itself.

---

## Example 4: Java Application Profile (Dynatrace Gateway)

Real-world Java profiling with JVM thread names.

=== "Structure"
```yaml
ResourceProfiles #9
└── Resource:
└── Process: java (Dynatrace Gateway)
├── executable: /opt/dynatrace/gateway/jre/bin/java
└── PID: 1791918

    └── Profile #0:
        ├── duration: 1.696402439 seconds
        ├── Total Samples: 6
        │
        └── Thread Activity:
            ├── DiskLogDataSink (Thread 1792372): 5 samples (83.3%)
            └── pool-CommLayer- (Thread 1792316): 1 sample (16.7%)
    ```

=== "Debug Output"
```
ResourceProfiles #9
Resource SchemaURL: https://opentelemetry.io/schemas/1.34.0
Resource attributes:
     -> container.id: Str(containerd://14ed152847dfa955a87220852a2aa3819fc881a27277fc98ac8ad0bfc58fa7db)
     -> host.name: Str(observable-profile-workers-4mzz5-l7jts)
     -> os.type: Str(linux)
     -> k8s.node.name: Str(observable-profile-workers-4mzz5-l7jts)
ScopeProfiles #0
ScopeProfiles SchemaURL: https://opentelemetry.io/schemas/1.34.0
InstrumentationScope go.opentelemetry.io/ebpf-profiler 
Profile #0
    Profile ID     : 
    Start time     : 2025-10-20 06:55:16.603837449 +0000 UTC
    Duration       : 1970-01-01 00:00:01.696402439 +0000 UTC
    Dropped attributes count: 0
    Sample #0
        Values: []
        Attributes:
             -> thread.name: DiskLogDataSink
             -> process.executable.name: java
             -> process.executable.path: /opt/dynatrace/gateway/jre/bin/java
             -> process.pid: %!s(int64=1791918)
             -> thread.id: %!s(int64=1792372)
    Sample #1
        Values: []
        Attributes:
             -> thread.name: DiskLogDataSink
             -> process.executable.name: java
             -> process.executable.path: /opt/dynatrace/gateway/jre/bin/java
             -> process.pid: %!s(int64=1791918)
             -> thread.id: %!s(int64=1792372)
    [... continues for 6 samples total ...]
```

### Key Observations

!!! success "Meaningful Thread Names"
Java provides rich thread naming: `DiskLogDataSink` and `pool-CommLayer-` immediately tell us what these threads are doing - disk I/O and communication layer work.

!!! warning "Hotspot Detection"
The `DiskLogDataSink` thread accounts for **83.3% of samples**, indicating this is likely a performance bottleneck. In a real scenario with values, you could quantify exactly how much CPU time this thread consumes.

---

## Example 5: Multi-Runtime Comparison

Let's compare how different runtimes appear in the profiling data:

| Runtime | Process | Thread Naming | Sample Attributes |
|---------|---------|---------------|-------------------|
| **Go** | kubelet, otelcol-contrib, controller | Generic ("kubelet", "otelcol-contrib") | Clean, minimal |
| **Python** | python3.12, locust | Generic ("python", "locust") | Simple process info |
| **Node.js** | node | Descriptive ("next-server (v1") | Framework visible |
| **Java** | java | Rich ("DiskLogDataSink", "pool-CommLayer-") | Detailed thread purpose |
| **.NET** | dotnet | Generic ("dotnet") | Basic |
| **Native** | runc, speaker | Matches executable name | Minimal overhead |

!!! tip "Language-Specific Insights"
- **Java**: Best thread naming, easiest to understand what's happening
- **Go**: Goroutines show as threads but with less descriptive names
- **Node.js**: Framework details visible in thread names
- **Python/Native**: Simplest profiles, less metadata

---

## Complete Mapping and Location Data

The debug output also shows the **lookup tables** used for efficient storage.

### Mapping Table (Executables & Libraries)

```
Mapping #0
    Memory start: 0
    Memory limit: 0
    File offset: 0
    File name: 0  # Empty - unnamed mapping
    Attributes: []

Mapping #1
    Memory start: 0
    Memory limit: 8192
    File offset: 0
    File name: 54  # string_table[54] = "linux-vdso.1.so"
    Attributes: [9]

Mapping #2
    Memory start: 0
    Memory limit: 0
    File offset: 0
    File name: 84  # string_table[84] = "vmlinux"
    Attributes: [12 13]

Mapping #3
    Memory start: 26890240
    Memory limit: 81899520
    File offset: 26886144
    File name: 249  # Specific binary
    Attributes: [34]
```

!!! info "What Are Mappings?"
Mappings identify which **executable or shared library** code belongs to:

    - **vmlinux**: Linux kernel
    - **linux-vdso.so**: Virtual dynamic shared object (syscall optimization)
    - **libc.so.6**: C standard library
    - Application binaries: /otelcol-contrib, /usr/bin/kubelet, etc.

### Location Table (Code Positions)

```
Location #1
    Mapping index: 0
    Address: 4719830
    Line #0
        Function index: 1
        Line: 722
        Column: 0
    Attributes: [1]
```

This location represents:
- Memory address: `0x480066` (4719830 in decimal)
- Function: `string_table[function[1].name]`
- Line 722 in the source file
- Mapping: References Mapping #0

### Function Table (Function Names)

```
Function #1
    Name: 5  # string_table[5] = "runtime.findObject"
    System name: 0
    Filename: 6  # string_table[6] = "runtime/mheap.go"
    Start line: 0

Function #20
    Name: 40  # string_table[40] = "encoding/json.ptrEncoder.encode"
    System name: 0
    Filename: 16  # string_table[16] = "runtime/asm_amd64.s"
    Start line: 0
```

!!! example "Go Runtime Functions Visible"
The profiler captured Go runtime internals:
- `runtime.findObject` - memory management
- `runtime.gcBgMarkWorker` - garbage collection
- `encoding/json` functions - JSON serialization

    This level of detail helps identify performance issues in both application and runtime code!

---

## String Table Samples

The string table deduplicates all strings. Here are some interesting entries:

```yaml
String Table (selected entries):
  [0]: ""  # Empty string at index 0
  [1]: "cpu"
  [2]: "nanoseconds"
  [3]: "samples"
  [4]: "count"
  [5]: "runtime.findObject"
  [6]: "runtime/mheap.go"
  [16]: "runtime/asm_amd64.s"
  [40]: "encoding/json.ptrEncoder.encode"
  [54]: "linux-vdso.1.so"
  [84]: "vmlinux"
  [145]: "k8s.io/kubernetes/pkg/kubelet/kubelet.go"
  [195]: "k8s.io/kubernetes/pkg/kubelet/cm/pod_container_manager_linux.go"
```

!!! tip "String Deduplication Efficiency"
Instead of repeating "runtime/asm_amd64.s" hundreds of times across multiple locations, it's stored once at index 16 and referenced everywhere needed. This dramatically reduces wire size!

---

## Summary Statistics

From this debug output batch:

| Metric | Value |
|--------|-------|
| Total ResourceProfiles | 10 |
| Total Profiles | 10 |
| Total Samples | 36 |
| Unique Processes | 10 |
| Unique Threads | ~30 |
| Languages Profiled | Go, Python, Node.js, Java, .NET, Native |
| Longest Profile Duration | 3.99 seconds (otelcol-contrib) |
| Most Active Process | otelcol-contrib (16 samples) |

---

## Next Steps

Now that you've seen real profiling data:

- **[Understand the hierarchy](../structure/hierarchy.md)** - See how these components fit together
- **[Explore use cases](../usecases/cpu-profiling.md)** - Learn how to extract insights
- **[Compare with pprof](../comparison/pprof-vs-otlp.md)** - Understand the differences

!!! question "Want to Collect Your Own Profiles?"
Check out the [OpenTelemetry eBPF Profiler](https://github.com/open-telemetry/opentelemetry-ebpf-profiler) to start collecting profiles from your Kubernetes cluster!