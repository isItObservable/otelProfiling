# OpenTelemetry Profile Data Structure

Welcome to the comprehensive guide for understanding OpenTelemetry's profiling data schema!

## What is OpenTelemetry Profiling?

OpenTelemetry Profiling is a new signal type added to OTLP that enables **continuous profiling** across multiple languages and runtimes. It provides code-level insights into application performance, helping you understand:

- 🔥 **CPU hotspots**: Which functions consume the most CPU time
- 💾 **Memory allocations**: Where your application allocates memory
- 🧵 **Thread activity**: Concurrency issues and thread behavior
- 🌱 **Energy efficiency**: Optimize for sustainability by reducing wasteful code paths

## Why This Documentation?

The OpenTelemetry profiling data model is complex and multi-layered. This guide provides:

✅ **Visual diagrams** showing the complete data hierarchy  
✅ **Real-world examples** from actual collector output  
✅ **Field-by-field explanations** of every component  
✅ **Comparison with pprof** to understand the differences  
✅ **Practical use cases** for extracting insights

## Quick Navigation

<div class="grid cards" markdown>

-   :material-file-tree:{ .lg .middle } __Data Structure__

    ---

    Understand the complete hierarchy from ProfilesData to individual Samples

    [:octicons-arrow-right-24: View Structure](structure/hierarchy.md)

-   :material-code-json:{ .lg .middle } __Real Examples__

    ---

    See actual profiling data from eBPF profiler, Java, Python, and Go applications

    [:octicons-arrow-right-24: View Examples](examples/debug-output.md)

-   :material-compare:{ .lg .middle } __pprof vs OTLP__

    ---

    Learn how OTLP profiling differs from traditional pprof format

    [:octicons-arrow-right-24: Compare](comparison/pprof-vs-otlp.md)

-   :material-lightbulb:{ .lg .middle } __Use Cases__

    ---

    Practical examples of extracting metrics and insights from profile data

    [:octicons-arrow-right-24: Explore](usecases/cpu-profiling.md)

</div>

## Data Flow Overview

```mermaid
graph TD
    A[Application Running] -->|Profiler Samples| B[Convert to OTLP]
    B -->|Enrich with Metadata| C[ProfilesData]
    C -->|Transmit via OTLP| D[OpenTelemetry Collector]
    D -->|Process & Transform| E[signal2metric connector]
    D -->|Export Raw Profiles| F[Profiling Backend]
    E -->|Export Metrics| G[Metrics Backend]
    
    style A fill:#e3f2fd
    style C fill:#f3e5f5
    style D fill:#fff3e0
    style F fill:#e8f5e9
    style G fill:#ffebee
```

## Current Status

!!! warning "Experimental Status"
Profiling in OpenTelemetry is currently **unstable** and marked as experimental. The spec and implementation are actively evolving. Enable with the `service.profilesSupport` feature gate.

!!! success "Production Ready Components"
- eBPF profiler (donated by Elastic)
- OpenTelemetry Collector support (since v0.112.0)
- Vendor support: Grafana Labs, Elastic, Parca, Coroot

## Key Features

### 🌐 Runtime-Agnostic
Works across Go, Java, Python, .NET, Node.js, and more

### 🔗 Cross-Signal Correlation
Link profiles to traces, metrics, and logs via trace_id and span_id

### ⚡ Low Overhead
Designed for continuous production profiling with minimal impact

### 📊 Metrics Integration
Extract time-series metrics from profiling data using signal2metric connector

### 🔧 Extensible
Support for future profile types: energy usage, mutex contention, I/O latency

## Getting Started

### Prerequisites

- OpenTelemetry Collector v0.112.0+
- Enable feature gate: `--feature-gates=service.profilesSupport`
- Profiling source: eBPF profiler, runtime profiler (Go pprof, Java JFR)

### Basic Configuration

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317

processors:
  k8sattributes:
    auth_type: serviceAccount
    extract:
      metadata:
        - k8s.namespace.name
        - k8s.pod.name

exporters:
  otlp/profiles:
    endpoint: pyroscope:4317

service:
  telemetry:
    profiles:
      enabled: true
  pipelines:
    profiles:
      receivers: [otlp]
      processors: [k8sattributes]
      exporters: [otlp/profiles]
```

## Community & Resources

- 📚 [OTEP 0239 - Profiles Data Model](https://github.com/open-telemetry/oteps/blob/main/text/profiles/0239-profiles-data-model.md)
- 💬 [Profiling SIG Slack](https://cloud-native.slack.com/archives/C03PQ4T1P1L)
- 🐛 [Report Issues](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues)
- 📖 [Official Documentation](https://opentelemetry.io/docs/specs/otel/profiles/)

## Next Steps

Ready to dive deeper? Start with understanding the [data structure hierarchy](structure/hierarchy.md) or jump straight to [real examples](examples/debug-output.md)!