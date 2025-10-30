# Profile Schema Field Reference

Complete reference for all fields in the OpenTelemetry Profile data model.

## Quick Navigation

- [ProfilesData](#profilesdata) - Root message
- [ResourceProfiles](#resourceprofiles) - Resource grouping
- [ScopeProfiles](#scopeprofiles) - Scope grouping
- [Profile](#profile) - Profile container
- [Sample](#sample) - Measurement data
- [Stacktrace](#stacktrace) - Call stack
- [Location](#location) - Code position
- [Mapping](#mapping) - Binary mapping
- [Function](#function) - Function info
- [Line](#line) - Line info
- [AttributeSet](#attributeset) - Shared attributes
- [Link](#link) - Trace correlation

---

## ProfilesData

**Root message for OTLP profiling data transmission.**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `resource_profiles` | repeated ResourceProfiles | Yes | Collection of profiles grouped by resource |

**Example:**
```yaml
ProfilesData:
  resource_profiles:
    - resource: {...}
      scope_profiles: [...]
    - resource: {...}
      scope_profiles: [...]
```

---

## ResourceProfiles

**Groups profiles by the resource (service, host, container) they originated from.**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `resource` | Resource | No | Resource information (service, host, K8s metadata) |
| `scope_profiles` | repeated ScopeProfiles | Yes | Profiles grouped by instrumentation scope |
| `schema_url` | string | No | Schema URL for resource attributes |

**Common Resource Attributes:**

| Attribute | Type | Description | Example |
|-----------|------|-------------|---------|
| `service.name` | string | Service name | `"payment-api"` |
| `service.version` | string | Service version | `"1.2.3"` |
| `service.namespace` | string | Service namespace | `"production"` |
| `host.name` | string | Host name | `"worker-node-01"` |
| `host.arch` | string | Architecture | `"amd64"` |
| `os.type` | string | OS type | `"linux"` |
| `container.id` | string | Container ID | `"containerd://abc123..."` |
| `k8s.namespace.name` | string | K8s namespace | `"production"` |
| `k8s.pod.name` | string | Pod name | `"api-7d8f9-xyz"` |
| `k8s.pod.uid` | string | Pod UID | `"abc-123-456"` |
| `k8s.deployment.name` | string | Deployment | `"payment-api"` |
| `k8s.node.name` | string | Node name | `"node-01"` |
| `cloud.provider` | string | Cloud provider | `"aws"`, `"gcp"`, `"azure"` |
| `cloud.region` | string | Cloud region | `"us-east-1"` |

**Example:**
```yaml
resource:
  attributes:
    service.name: "payment-api"
    service.version: "1.2.3"
    k8s.namespace.name: "production"
    k8s.pod.name: "payment-api-7d8f9-xyz"
    host.name: "worker-01"
```

---

## ScopeProfiles

**Groups profiles by the instrumentation scope (profiler) that created them.**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `scope` | InstrumentationScope | No | Information about the profiler |
| `profiles` | repeated Profile | Yes | Actual profile snapshots |
| `schema_url` | string | No | Schema URL for scope |

**InstrumentationScope Fields:**

| Field | Type | Description | Example |
|-------|------|-------------|---------|
| `name` | string | Profiler name | `"go.opentelemetry.io/ebpf-profiler"` |
| `version` | string | Profiler version | `"1.0.0"` |
| `attributes` | repeated KeyValue | Additional metadata | `{"profiler.type": "ebpf"}` |

**Example:**
```yaml
scope:
  name: "go.opentelemetry.io/ebpf-profiler"
  version: "1.0.0"
  attributes:
    profiler.type: "ebpf"
    profiler.language: "multi"
```

---

## Profile

**A single profiling snapshot with time boundaries and measurement data.**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `profile_id` | bytes | Yes | Globally unique 16-byte identifier |
| `start_time_unix_nano` | uint64 | Yes | Start time (UNIX epoch nanoseconds) |
| `end_time_unix_nano` | uint64 | Yes | End time (UNIX epoch nanoseconds) |
| `attributes` | repeated KeyValue | No | Profile-level attributes |
| `dropped_attributes_count` | uint32 | No | Number of dropped attributes |
| `original_payload` | bytes | No | Original pprof/JFR payload (optional) |
| `sample` | repeated Sample | Yes | The actual measurements |
| `stacktraces` | repeated Stacktrace | No | Lookup table of call stacks |
| `mapping` | repeated Mapping | No | Lookup table of binary mappings |
| `location` | repeated Location | No | Lookup table of code locations |
| `function` | repeated Function | No | Lookup table of functions |
| `attribute_table` | repeated AttributeSet | No | Lookup table of shared attributes |
| `string_table` | repeated string | Yes | Lookup table of deduplicated strings |
| `profile_type` | ValueType | No | Type of profile (CPU, heap, etc.) |
| `sample_type` | repeated ValueType | No | Types of sample values |
| `period_type` | ValueType | No | Sampling period type |
| `period` | int64 | No | Sampling period |
| `comment` | repeated int64 | No | Comments (indices into string_table) |
| `default_sample_type` | int64 | No | Default sample type index |

**Common Profile Attributes:**

| Attribute | Type | Description | Example |
|-----------|------|-------------|---------|
| `profile.type` | string | Type of profile | `"cpu"`, `"heap"`, `"goroutine"` |
| `profile.period` | int64 | Sampling period | `10000000` (10ms) |
| `profile.duration_ms` | int64 | Duration in ms | `3987` |

**ValueType:**

| Field | Type | Description |
|-------|------|-------------|
| `type_index` | int64 | Type string index in string_table |
| `unit_index` | int64 | Unit string index in string_table |

**Example:**
```yaml
profile:
  profile_id: [16 random bytes]
  start_time_unix_nano: 1698765432000000000
  end_time_unix_nano: 1698765436000000000
  attributes:
    profile.type: "cpu"
    profile.period: 10000000
  sample: [...]
  stacktraces: [...]
  string_table: ["", "cpu", "nanoseconds", ...]
```

---

## Sample

**A single profiling measurement representing one observation.**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `stacktrace_id_index` | uint32 | No | Index into stacktraces table |
| `value` | repeated int64 | Yes | Measurement values (e.g., CPU time) |
| `attribute_indices` | repeated uint32 | No | Indices into attribute_table |
| `link` | Link | No | Link to trace span |
| `timestamps_unix_nano` | repeated uint64 | No | Sample timestamps |

**Common Sample Attributes:**

| Attribute | Type | Description | Example |
|-----------|------|-------------|---------|
| `function.name` | string | Function name | `"handleRequest"` |
| `thread.id` | int64 | Thread ID | `12345` |
| `thread.name` | string | Thread name | `"worker-3"` |
| `process.pid` | int64 | Process ID | `54321` |
| `process.executable.name` | string | Executable | `"myapp"` |
| `process.executable.path` | string | Full path | `"/usr/bin/myapp"` |
| `runtime.name` | string | Runtime | `"go"`, `"java"`, `"python"` |
| `code.filepath` | string | Source file | `"/app/handlers.go"` |
| `code.lineno` | int64 | Line number | `247` |
| `code.function` | string | Function | `"handleRequest"` |

**Value Interpretation:**

For CPU profiles:
- `value[0]` = CPU time in nanoseconds
- Example: `[1500000]` = 1.5 milliseconds

For heap profiles:
- `value[0]` = Allocated bytes
- `value[1]` = Allocation count (optional)

**Example:**
```yaml
sample:
  stacktrace_id_index: 42
  value: [1500000]  # 1.5ms CPU time
  attribute_indices: [10]  # Points to AttributeSet #10
  link:
    trace_id: [16 bytes]
    span_id: [8 bytes]
```

---

## Stacktrace

**Represents a call stack (sequence of function calls).**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `location_index` | repeated uint32 | Yes | Ordered list of location indices |

**Example:**
```yaml
stacktrace:
  location_index: [101, 102, 103]  # main() → handleRequest() → processData()
```

**Interpretation:**
- Index 101 → deepest function (processData)
- Index 102 → caller (handleRequest)
- Index 103 → top-level (main)

---

## Location

**A single position in code (function + line number + memory address).**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `mapping_index` | uint32 | No | Index into mapping table |
| `address` | uint64 | No | Memory address |
| `line` | repeated Line | No | Source line information |
| `is_folded` | bool | No | Whether this location is folded |
| `attribute_indices` | repeated uint32 | No | Indices into attribute_table |

**Example:**
```yaml
location:
  mapping_index: 5
  address: 0x456789
  line:
    - function_index: 20
      line: 247
      column: 0
  is_folded: false
```

---

## Line

**Source code line information within a location.**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `function_index` | uint32 | No | Index into function table |
| `line` | int64 | No | Line number in source file |
| `column` | int64 | No | Column number |

**Example:**
```yaml
line:
  function_index: 20  # Points to Function #20
  line: 247
  column: 0
```

---

## Mapping

**Binary/library mapping information (which executable or shared library).**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `memory_start` | uint64 | No | Start of address range |
| `memory_limit` | uint64 | No | End of address range |
| `file_offset` | uint64 | No | Offset in binary file |
| `filename_index` | uint32 | No | Index into string_table for filename |
| `build_id_index` | uint32 | No | Index into string_table for build ID |
| `symbolic_info` | SymbolFidelity | No | Symbol information quality |
| `attribute_indices` | repeated uint32 | No | Indices into attribute_table |

**SymbolFidelity Values:**

| Value | Description |
|-------|-------------|
| `SYMBOL_FIDELITY_UNSPECIFIED` | Unknown |
| `SYMBOL_FIDELITY_NONE` | No symbols |
| `SYMBOL_FIDELITY_LINE` | Line numbers only |
| `SYMBOL_FIDELITY_FUNCTION` | Function names only |
| `SYMBOL_FIDELITY_FULL` | Complete debug info |

**Common Mapping Attributes:**

| Attribute | Type | Description |
|-----------|------|-------------|
| `process.executable.build_id.gnu` | string | GNU build ID |
| `process.executable.build_id.go` | string | Go build ID |
| `process.executable.build_id.htlhash` | string | Hash-based build ID |

**Example:**
```yaml
mapping:
  memory_start: 26890240
  memory_limit: 81899520
  file_offset: 26886144
  filename_index: 54  # string_table[54] = "/usr/bin/myapp"
  build_id_index: 55  # string_table[55] = "abc123..."
  symbolic_info: SYMBOL_FIDELITY_FULL
```

---

## Function

**Function/method information.**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name_index` | uint32 | No | Index into string_table for name |
| `system_name_index` | uint32 | No | Index for system/mangled name |
| `filename_index` | uint32 | No | Index into string_table for source file |
| `start_line` | int64 | No | Starting line number |

**Example:**
```yaml
function:
  name_index: 40        # string_table[40] = "handleRequest"
  system_name_index: 0  # Not used
  filename_index: 16    # string_table[16] = "/app/handlers.go"
  start_line: 240
```

---

## AttributeSet

**Shared attributes for deduplication (referenced by multiple samples/locations).**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `attributes` | repeated KeyValue | Yes | Key-value pairs |

**Example:**
```yaml
attribute_set:
  attributes:
    - key: "function.name"
      value: "handleRequest"
    - key: "thread.id"
      value: 12345
    - key: "runtime.name"
      value: "go"
```

---

## Link

**Links a profile sample to a distributed trace span.**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `trace_id` | bytes | No | Trace ID (16 bytes) |
| `span_id` | bytes | No | Span ID (8 bytes) |

**Example:**
```yaml
link:
  trace_id: [16 random bytes representing trace ID]
  span_id: [8 random bytes representing span ID]
```

**Use Case:**
```
Distributed Trace (Slow Request)
└── Span: HTTP Request (took 2 seconds)
    └── Profile Samples with Link
        → Shows which functions consumed the 2 seconds
```

---

## Data Size Optimization

### String Deduplication

All strings referenced by index in `string_table`:

```yaml
string_table:
  [0]: ""  # Always empty string at index 0
  [1]: "cpu"
  [2]: "nanoseconds"
  [40]: "handleRequest"
  [54]: "/usr/bin/myapp"
```

**Benefit:** String "handleRequest" stored once, referenced 100 times = massive savings

### Stacktrace Sharing

Multiple samples can reference the same stacktrace:

```yaml
stacktraces:
  [42]: {location_index: [101, 102, 103]}

samples:
  - {stacktrace_id_index: 42, value: [1000000]}
  - {stacktrace_id_index: 42, value: [1500000]}
  - {stacktrace_id_index: 42, value: [1200000]}
```

**Benefit:** Stack stored once, referenced many times

### AttributeSet Sharing

Common attributes shared across samples:

```yaml
attribute_table:
  [10]: {attributes: [{key: "function.name", value: "parseJSON"}]}

samples:
  - {attribute_indices: [10], value: [1000000]}
  - {attribute_indices: [10], value: [1500000]}
```

---

## Field Access in OTTL

### Resource Context

```yaml
resource.attributes["service.name"]
resource.attributes["k8s.pod.name"]
```

### Scope Context

```yaml
scope.name
scope.version
scope.attributes["profiler.type"]
```

### Profile Context

```yaml
profile.profile_id
profile.start_time_unix_nano
profile.end_time_unix_nano
profile.attributes["profile.type"]
```

### Sample Context

```yaml
value_double  # First value as double
value[0]      # First value
value[1]      # Second value (if present)
attributes["function.name"]
attributes["thread.id"]
```

---

## Common Patterns

### CPU Profiling

```yaml
profile:
  profile_type:
    type_index: 1  # "cpu"
    unit_index: 2  # "nanoseconds"
  sample_type:
    - type_index: 3  # "samples"
      unit_index: 4  # "count"
  sample:
    - value: [1500000]  # 1.5ms CPU time
```

### Memory/Heap Profiling

```yaml
profile:
  profile_type:
    type_index: 5  # "heap"
    unit_index: 6  # "bytes"
  sample_type:
    - type_index: 7  # "alloc_objects"
      unit_index: 4  # "count"
    - type_index: 8  # "alloc_space"
      unit_index: 6  # "bytes"
  sample:
    - value: [10, 1024]  # 10 objects, 1024 bytes
```

---

## Next Steps

- **[Semantic Conventions →](semconv.md)** - Standard attribute names
- **[Data Structure →](../structure/hierarchy.md)** - Complete hierarchy
- **[Examples →](../examples/debug-output.md)** - See real data

## Resources

- [OTLP Profiles Proto](https://github.com/open-telemetry/opentelemetry-proto-profile)
- [Semantic Conventions](https://opentelemetry.io/docs/specs/semconv/attributes-registry/profile/)
- [OTEP 0239](https://github.com/open-telemetry/oteps/blob/main/text/profiles/0239-profiles-data-model.md)