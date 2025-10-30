# Data Structure Hierarchy

This page provides a complete visual breakdown of the OpenTelemetry Profile data structure, from the top-level OTLP message down to individual code locations.

## Complete Hierarchy Diagram

```mermaid
graph TD
    A[ProfilesData] -->|contains| B[ResourceProfiles]
    B -->|contains| C[Resource]
    B -->|contains| D[ScopeProfiles]
    D -->|contains| E[InstrumentationScope]
    D -->|contains| F[Profile]
    F -->|contains| G[Sample]
    F -->|contains| H[Stacktrace]
    F -->|contains| I[Location]
    F -->|contains| J[Mapping]
    F -->|contains| K[Function]
    F -->|contains| L[AttributeSet]
    F -->|contains| M[string_table]
    G -->|references| H
    G -->|references| L
    H -->|references| I
    I -->|references| J
    I -->|references| K
    
    style A fill:#4CAF50,color:#fff
    style B fill:#2196F3,color:#fff
    style C fill:#03A9F4,color:#fff
    style D fill:#FF9800,color:#fff
    style E fill:#FFC107,color:#000
    style F fill:#9C27B0,color:#fff
    style G fill:#F44336,color:#fff
    style H fill:#00BCD4,color:#fff
    style I fill:#00BCD4,color:#fff
    style J fill:#607D8B,color:#fff
    style K fill:#607D8B,color:#fff
    style L fill:#607D8B,color:#fff
    style M fill:#607D8B,color:#fff
```

## Layer-by-Layer Breakdown

### Layer 1: OTLP Root

#### ProfilesData
The top-level message transmitted over OTLP (gRPC or HTTP).

```protobuf
message ProfilesData {
  repeated ResourceProfiles resource_profiles = 1;
}
```

**Purpose**: Container for all profiling data in a single OTLP request. May contain profiles from multiple resources (services, hosts, containers).

---

### Layer 2: Resource Context

#### ResourceProfiles
Groups profiles by the resource they originated from.

```protobuf
message ResourceProfiles {
  Resource resource = 1;
  repeated ScopeProfiles scope_profiles = 2;
  string schema_url = 3;
}
```

**Key Fields**:

| Field | Type | Description |
|-------|------|-------------|
| `resource` | Resource | Identifies the source: service name, host, cloud instance, Kubernetes pod |
| `scope_profiles` | repeated | Profiles grouped by instrumentation scope |
| `schema_url` | string | Schema version for resource attributes |

**Example Resource Attributes**:
```yaml
resource:
  service.name: "my-api"
  service.version: "1.2.3"
  host.name: "worker-node-42"
  k8s.namespace.name: "production"
  k8s.pod.name: "my-api-7d8f9-xyz"
  cloud.provider: "aws"
  cloud.region: "us-east-1"
```

---

### Layer 3: Instrumentation Scope

#### ScopeProfiles
Groups profiles by the profiler/instrumentation library that created them.

```protobuf
message ScopeProfiles {
  InstrumentationScope scope = 1;
  repeated Profile profiles = 2;
  string schema_url = 3;
}
```

**Key Fields**:

| Field | Type | Description |
|-------|------|-------------|
| `scope` | InstrumentationScope | Identifies the profiler (name + version) |
| `profiles` | repeated | The actual profile snapshots |
| `schema_url` | string | Schema version for scope |

**Example Scope**:
```yaml
scope:
  name: "go.opentelemetry.io/ebpf-profiler"
  version: "1.0.0"
```

---

### Layer 4: Profile Container

#### Profile
A single profiling snapshot with time boundaries and lookup tables.

```protobuf
message Profile {
  bytes profile_id = 1;              // 16-byte unique ID
  uint64 start_time_unix_nano = 2;   // Start time
  uint64 end_time_unix_nano = 3;     // End time
  repeated KeyValue attributes = 4;   // Profile-level attributes
  uint32 dropped_attributes_count = 5;
  bytes original_payload = 6;         // Optional: original pprof/JFR
  
  // The actual measurements
  repeated Sample sample = 7;
  
  // Lookup tables for efficiency
  repeated Stacktrace stacktraces = 8;
  repeated Mapping mapping = 9;
  repeated Location location = 10;
  repeated Function function = 11;
  repeated AttributeSet attribute_table = 12;
  repeated string string_table = 13;
}
```

**Lookup Table Strategy**:

The Profile uses **index-based references** to avoid duplication:

- Samples reference Stacktraces by index
- Stacktraces reference Locations by index
- Locations reference Mappings and Functions by index
- All strings stored in string_table, referenced by index

This dramatically reduces wire size and memory usage!

---

### Layer 5: Sample (The Measurement)

#### Sample
The core data point - a single profiling measurement.

```protobuf
message Sample {
  uint32 stacktrace_id_index = 1;         // Points to Stacktrace
  repeated int64 value = 2;               // The measurements
  repeated uint32 attribute_indices = 3;  // Sample attributes
  Link link = 4;                          // Optional trace correlation
  repeated uint64 timestamps_unix_nano = 5;
}
```

**Key Concepts**:

- **`value`**: Array of measurements (e.g., [CPU_nanoseconds, allocation_count])
- **`stacktrace_id_index`**: References the call stack when this sample was taken
- **`attribute_indices`**: Metadata like function name, thread ID, runtime
- **`link`**: Connects to distributed traces via trace_id and span_id

**Example Sample**:
```yaml
sample:
  stacktrace_id_index: 42
  value: [1500000]  # 1.5ms of CPU time
  attributes:
    function.name: "handleRequest"
    thread.id: "7"
    thread.name: "worker-3"
    runtime.name: "go"
```

---

### Layer 6: Call Stack Components

#### Stacktrace
Represents the complete call stack.

```protobuf
message Stacktrace {
  repeated uint32 location_index = 1;  // Ordered list of locations
}
```

**Example**: `[location_101, location_102, location_103]` represents:
```
main() → handleRequest() → processData()
```

#### Location
A single position in the code.

```protobuf
message Location {
  uint32 mapping_index = 1;             // Which binary/library
  uint64 address = 2;                   // Memory address
  repeated Line line = 3;               // Source code line(s)
  bool is_folded = 4;
  repeated uint32 attribute_indices = 5;
}
```

#### Line
Source code line information.

```protobuf
message Line {
  uint32 function_index = 1;  // Which function
  int64 line = 2;             // Line number
  int64 column = 3;           // Column number
}
```

**Example Location**:
```yaml
location:
  mapping_index: 5
  address: 0x456789
  line:
    function_index: 20
    line: 247
    column: 0
```

---

### Layer 7: Metadata Components

#### Mapping
Binary/library mapping information.

```protobuf
message Mapping {
  uint64 memory_start = 1;
  uint64 memory_limit = 2;
  uint64 file_offset = 3;
  uint32 filename_index = 4;           // e.g., "/usr/bin/myapp"
  uint32 build_id_index = 5;           // Build identifier
  SymbolFidelity symbolic_info = 6;
  repeated uint32 attribute_indices = 7;
}
```

**Purpose**: Identifies which executable or shared library the code comes from.

#### Function
Function/method information.

```protobuf
message Function {
  uint32 name_index = 1;        // Function name
  uint32 system_name_index = 2; // System/mangled name
  uint32 filename_index = 3;    // Source file
  int64 start_line = 4;         // Starting line
}
```

**Example**:
```yaml
function:
  name: "handleRequest"
  filename: "/app/handlers.go"
  start_line: 240
```

#### AttributeSet
Shared attributes for deduplication.

```protobuf
message AttributeSet {
  repeated KeyValue attributes = 1;
}
```

Multiple Samples can reference the same AttributeSet, avoiding duplication.

---

## Real-World Example Flow

Let's trace a single CPU sample through the entire hierarchy:

```yaml
ProfilesData
└── ResourceProfiles #0
    ├── Resource:
    │   ├── container.id: "containerd://6048ee..."
    │   ├── host.name: "observable-profile-workers-4mzz5-l7jts"
    │   ├── k8s.node.name: "observable-profile-workers-4mzz5-l7jts"
    │   └── os.type: "linux"
    │
    └── ScopeProfiles #0
        ├── Scope:
        │   └── name: "go.opentelemetry.io/ebpf-profiler"
        │
        └── Profile #0
            ├── profile_id: <16 bytes>
            ├── start_time: 2025-10-20 06:55:16.721186604
            ├── end_time: 2025-10-20 06:55:20.709051988
            │
            ├── Sample #0:
            │   ├── stacktrace_id_index: 42
            │   ├── value: []  # Empty in this example
            │   └── attributes:
            │       ├── thread.name: "otelcol-contrib"
            │       ├── process.executable.name: "otelcol-contrib"
            │       ├── process.executable.path: "/otelcol-contrib"
            │       ├── process.pid: 249235
            │       └── thread.id: 249405
            │
            ├── Stacktrace #42:
            │   └── location_indices: [101, 102, 103]
            │
            ├── Location #101:
            │   ├── mapping_index: 0
            │   ├── address: 0x456789
            │   └── line:
            │       ├── function_index: 20
            │       ├── line: 247
            │       └── column: 0
            │
            ├── Mapping #0:
            │   ├── filename_index: 54
            │   └── build_id_index: 55
            │
            ├── Function #20:
            │   ├── name_index: 40  → string_table[40] = "handleRequest"
            │   └── filename_index: 16 → string_table[16] = "/app/handlers.go"
            │
            └── string_table:
                [0]: ""
                [16]: "/app/handlers.go"
                [40]: "handleRequest"
                [54]: "/otelcol-contrib"
                ...
```

## Key Design Principles

### 1. **Lookup Tables**
All reusable data (Stacktraces, Locations, Functions, Mappings, Strings, AttributeSets) are stored in lookup tables and referenced by index. This avoids duplication.

### 2. **String Deduplication**
All strings are stored once in `string_table`. Every string reference uses an index instead of repeating the string.

### 3. **Call Stack Sharing**
Multiple Samples can reference the same Stacktrace if they have the same call stack, dramatically reducing data size.

### 4. **Attribute Sharing**
AttributeSets can be shared across multiple Samples, Locations, or Mappings.

### 5. **Index-Based References**
Everything uses integer indices instead of pointers or duplicated data, making the format compact and efficient for wire transmission.

## Comparison with Traditional Profiling

| Aspect | Traditional pprof | OTLP Profiling |
|--------|-------------------|----------------|
| Resource Context | ❌ Not present | ✅ Full Resource attributes |
| Instrumentation Scope | ❌ Not present | ✅ Identifies profiler source |
| Profile ID | ❌ Not standardized | ✅ Required 16-byte UUID |
| Call Stack Sharing | ❌ Each Sample has own list | ✅ Shared Stacktrace table |
| Cross-Signal Correlation | ❌ Not built-in | ✅ Link to trace_id/span_id |
| Multi-Runtime Support | ⚠️ Go-centric | ✅ Language-agnostic |

## Next Steps

- [See real examples →](../examples/debug-output.md)
- [Explore field reference →](../reference/fields.md)
- [Compare with pprof →](../comparison/pprof-vs-otlp.md)