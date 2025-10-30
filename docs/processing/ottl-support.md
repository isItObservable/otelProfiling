# OTTL Support for Profiles

OTTL (OpenTelemetry Transformation Language) provides a powerful way to transform, filter, and enrich profiling data in the OpenTelemetry Collector.

## What is OTTL?

OTTL is a domain-specific language for manipulating telemetry data. Think of it as "SQL for OpenTelemetry signals."

```yaml
# Example: Add environment label to all profiles
transform/profiles:
  profile_statements:
    - context: resource
      statements:
        - set(attributes["deployment.environment"], "production")
```

## Profile Contexts

OTTL for profiles operates on three contexts:

### 1. Resource Context

Modifies **resource-level attributes** (service, host, K8s metadata).

```yaml
processors:
  transform/profiles:
    profile_statements:
      - context: resource
        statements:
          # Add missing service name
          - set(attributes["service.name"], "unknown") where attributes["service.name"] == nil
          
          # Normalize environment
          - set(attributes["deployment.environment"], "prod") where attributes["deployment.environment"] == "production"
          
          # Add region from host
          - set(attributes["cloud.region"], ExtractPatterns(attributes["host.name"], "(?Pus-[a-z]+-[0-9]+)"))
```

**Available fields:**
- `attributes["key"]` - Resource attributes
- `schema_url` - Resource schema URL

### 2. Scope Context

Modifies **instrumentation scope** information.

```yaml
processors:
  transform/profiles:
    profile_statements:
      - context: scope
        statements:
          # Tag profiler version
          - set(attributes["profiler.type"], "ebpf") where name == "go.opentelemetry.io/ebpf-profiler"
          
          # Normalize scope names
          - set(name, "ebpf-profiler") where name == "go.opentelemetry.io/ebpf-profiler"
```

**Available fields:**
- `name` - Scope name
- `version` - Scope version
- `attributes["key"]` - Scope attributes

### 3. Profile Context

Modifies **profile-level** data and samples.

```yaml
processors:
  transform/profiles:
    profile_statements:
      - context: profile
        statements:
          # Add profile type attribute
          - set(attributes["profile.type"], "cpu")
          
          # Filter samples by thread name
          - drop() where attributes["thread.name"] == "idle"
          
          # Enrich with calculated duration
          - set(attributes["profile.duration_ms"], (end_time_unix_nano - start_time_unix_nano) / 1000000)
```

**Available fields:**
- `profile_id` - Unique profile ID
- `start_time_unix_nano` - Start time
- `end_time_unix_nano` - End time
- `attributes["key"]` - Profile attributes
- `dropped_attributes_count` - Dropped attribute count

---

## Common OTTL Operations

### Setting Attributes

```yaml
# Set static value
- set(attributes["env"], "production")

# Set from another attribute
- set(attributes["service_name"], attributes["k8s.deployment.name"])

# Conditional set
- set(attributes["priority"], "high") where attributes["service.name"] == "payment-api"
```

### Deleting Attributes

```yaml
# Delete sensitive data
- delete_key(attributes, "internal.debug.info")

# Delete matching pattern
- delete_matching_keys(attributes, "^temp\\..*")
```

### Type Conversions

```yaml
# Convert to int
- set(attributes["pid"], Int(attributes["process.pid"]))

# Convert to string
- set(attributes["thread_id_str"], String(attributes["thread.id"]))

# Convert to double
- set(attributes["duration_sec"], Double(attributes["duration_ms"]) / 1000.0)
```

### String Operations

```yaml
# Concatenate
- set(attributes["full_name"], Concat([attributes["service.name"], "-", attributes["env"]], ""))

# Extract with regex
- set(attributes["pod_index"], ExtractPatterns(attributes["k8s.pod.name"], "pod-([0-9]+)"))

# Replace
- set(attributes["clean_name"], replace_pattern(attributes["function.name"], "", ""))

# Split
- set(attributes["namespace"], Split(attributes["k8s.pod.name"], "-")[0])
```

### Conditional Logic

```yaml
# If-then-else
- set(attributes["tier"], "critical") where attributes["service.name"] in ["payment", "auth"]
- set(attributes["tier"], "standard") where attributes["tier"] == nil

# Multiple conditions (AND)
- set(attributes["alert"], true) where attributes["cpu_percent"] > 80 and attributes["env"] == "production"

# Multiple conditions (OR)
- drop() where attributes["thread.name"] == "idle" or attributes["thread.name"] == "GC"
```

---

## Real-World Examples

### Example 1: Normalize Service Names

**Problem:** Different naming conventions across teams.

```yaml
transform/normalize:
  profile_statements:
    - context: resource
      statements:
        # Remove environment suffix
        - set(attributes["service.name"], replace_pattern(attributes["service.name"], "-prod$", ""))
        - set(attributes["service.name"], replace_pattern(attributes["service.name"], "-staging$", ""))
        
        # Convert to lowercase
        - set(attributes["service.name"], Lower Case(attributes["service.name"]))
        
        # Extract base name
        - set(attributes["service.base_name"], Split(attributes["service.name"], "-")[0])
```

### Example 2: Enrich with Business Context

**Problem:** Need to tag profiles with cost center, team, etc.

```yaml
transform/enrich:
  profile_statements:
    - context: resource
      statements:
        # Map service to team
        - set(attributes["team"], "payments") where attributes["service.name"] in ["payment-api", "billing-service"]
        - set(attributes["team"], "platform") where attributes["service.name"] in ["auth-service", "gateway"]
        
        # Add cost center
        - set(attributes["cost_center"], "engineering") where attributes["team"] != nil
        
        # Add SLA tier
        - set(attributes["sla"], "tier1") where attributes["service.name"] in ["payment-api", "auth-service"]
        - set(attributes["sla"], "tier2") where attributes["sla"] == nil
```

### Example 3: Filter Noisy Profiles

**Problem:** Too many profiles from test/debug processes.

```yaml
filter/profiles:
  profiles:
    # Use OTTL expressions
    exclude:
      match_type: expr
      expressions:
        # Drop profiles from test namespaces
        - 'resource.attributes["k8s.namespace.name"] == "test"'
        
        # Drop profiles with no samples
        - 'profile.sample_count == 0'
        
        # Drop idle threads
        - 'attributes["thread.name"] == "idle"'
        
        # Drop short-lived profiles
        - '(profile.end_time_unix_nano - profile.start_time_unix_nano) < 1000000000'  # < 1 second
```

### Example 4: Sample Attribute Manipulation

**Problem:** Need to clean up or enrich sample-level attributes.

```yaml
transform/samples:
  profile_statements:
    - context: profile
      statements:
        # Normalize function names (remove templates)
        - set(attributes["function.name"], replace_pattern(attributes["function.name"], "]+>", ""))
        
        # Extract package from function name
        - set(attributes["package"], Split(attributes["function.name"], ".")[0])
        
        # Add computed fields
        - set(attributes["is_gc"], true) where attributes["function.name"] starts with "runtime.gc"
        - set(attributes["is_network"], true) where attributes["function.name"] contains "net."
```

### Example 5: Conditional Routing

**Problem:** Route high-CPU profiles to different backend.

```yaml
transform/tag:
  profile_statements:
    - context: profile
      statements:
        # Calculate total CPU from samples
        - set(attributes["total_cpu_ns"], Sum(value))
        
        # Tag high-CPU profiles
        - set(attributes["cpu_category"], "high") where Int(attributes["total_cpu_ns"]) > 1000000000  # > 1 second
        - set(attributes["cpu_category"], "normal") where attributes["cpu_category"] == nil

# Then route based on tag
routing:
  from_attribute: cpu_category
  table:
    - value: high
      exporters: [otlp/high-priority]
    - value: normal
      exporters: [otlp/normal]
```

---

## Available OTTL Functions

### String Functions

| Function | Description | Example |
|----------|-------------|---------|
| `Concat()` | Join strings | `Concat([attr["a"], "-", attr["b"]], "")` |
| `Split()` | Split string | `Split(attr["name"], "-")[0]` |
| `Substring()` | Extract substring | `Substring(attr["id"], 0, 8)` |
| `Upper()` | Uppercase | `Upper(attr["name"])` |
| `Lower()` | Lowercase | `Lower(attr["name"])` |
| `Trim()` | Remove whitespace | `Trim(attr["value"])` |
| `replace_pattern()` | Regex replace | `replace_pattern(attr["name"], "[0-9]+", "N")` |
| `ExtractPatterns()` | Regex extract | `ExtractPatterns(attr["pod"], "pod-([0-9]+)")` |

### Type Conversion Functions

| Function | Description | Example |
|----------|-------------|---------|
| `Int()` | To integer | `Int(attr["count"])` |
| `String()` | To string | `String(attr["pid"])` |
| `Double()` | To float | `Double(attr["value"])` |
| `Bool()` | To boolean | `Bool(attr["enabled"])` |

### Conditional Functions

| Function | Description | Example |
|----------|-------------|---------|
| `IsMatch()` | Regex match | `IsMatch(attr["name"], "^prod-.*")` |
| `IsString()` | Type check | `IsString(attr["value"])` |
| `IsInt()` | Type check | `IsInt(attr["count"])` |
| `IsBool()` | Type check | `IsBool(attr["flag"])` |

### Aggregation Functions

| Function | Description | Example |
|----------|-------------|---------|
| `Sum()` | Sum values | `Sum(value)` |
| `Len()` | Array length | `Len(attributes)` |

### Utility Functions

| Function | Description | Example |
|----------|-------------|---------|
| `Time()` | Current time | `Time()` |
| `TruncateTime()` | Truncate timestamp | `TruncateTime(time, Duration("1h"))` |
| `Duration()` | Parse duration | `Duration("5m")` |

---

## Performance Considerations

### Best Practices

**DO:**
✅ Use simple conditions when possible
✅ Filter early in the pipeline
✅ Batch transformations
✅ Use indexed attribute access

**DON'T:**
❌ Use complex regex in hot path
❌ Transform every sample (high cardinality)
❌ Nest multiple conditionals deeply
❌ Perform expensive operations on high-frequency data

### Optimization Example

❌ **Inefficient:**
```yaml
- set(attributes["clean"], replace_pattern(replace_pattern(replace_pattern(
    attributes["name"], "pattern1", ""), "pattern2", ""), "pattern3", ""))
```

✅ **Efficient:**
```yaml
- set(attributes["clean"], replace_pattern(attributes["name"], "pattern1|pattern2|pattern3", ""))
```

---

## Debugging OTTL Statements

### Enable Debug Logging

```yaml
service:
  telemetry:
    logs:
      level: debug
```

### Test Transformations

```yaml
# Add debug exporter
exporters:
  debug:
    verbosity: detailed

service:
  pipelines:
    profiles:
      receivers: [otlp]
      processors: [transform/test]
      exporters: [debug]  # See transformed data
```

### Common Errors

**Error:** `unknown attribute key`
```
Solution: Check attribute exists
- set(attr["new"], attr["old"]) where attr["old"] != nil
```

**Error:** `type mismatch`
```
Solution: Add type conversion
- set(attr["count"], Int(attr["count_str"]))
```

**Error:** `invalid regex`
```
Solution: Escape special characters
- replace_pattern(attr["name"], "\\[.*\\]", "")
```

---

## Complete Example: Production Pipeline

```yaml
processors:
  # 1. Enrich with Kubernetes metadata
  k8sattributes:
    auth_type: serviceAccount
    extract:
      metadata:
        - k8s.namespace.name
        - k8s.pod.name
        - k8s.deployment.name
  
  # 2. Detect cloud/system resources
  resourcedetection:
    detectors: [env, system, gcp, aws, kubernetes]
  
  # 3. Transform and normalize
  transform/profiles:
    profile_statements:
      # Resource level
      - context: resource
        statements:
          # Normalize service names
          - set(attributes["service.name"], Lower(attributes["service.name"]))
          - set(attributes["service.name"], replace_pattern(attributes["service.name"], "-[a-z0-9]+-[a-z0-9]+$", ""))
          
          # Add business context
          - set(attributes["team"], "payments") where attributes["service.name"] in ["payment-api", "billing"]
          - set(attributes["team"], "platform") where attributes["team"] == nil
          
          # Tag environment
          - set(attributes["env"], "prod") where attributes["k8s.namespace.name"] == "production"
          - set(attributes["env"], "staging") where attributes["k8s.namespace.name"] == "staging"
      
      # Profile level
      - context: profile
        statements:
          # Calculate duration
          - set(attributes["duration_ms"], (end_time_unix_nano - start_time_unix_nano) / 1000000)
          
          # Tag profile type
          - set(attributes["profile.type"], "cpu") where attributes["profile.type"] == nil
          
          # Clean function names
          - set(attributes["function.name"], replace_pattern(attributes["function.name"], "", ""))
  
  # 4. Filter noise
  filter/profiles:
    profiles:
      exclude:
        match_type: expr
        expressions:
          - 'resource.attributes["k8s.namespace.name"] == "kube-system"'
          - 'resource.attributes["env"] == "test"'
          - 'attributes["thread.name"] == "idle"'
  
  # 5. Batch for efficiency
  batch:
    timeout: 10s
    send_batch_size: 100

service:
  pipelines:
    profiles:
      receivers: [otlp]
      processors: 
        - k8sattributes
        - resourcedetection
        - transform/profiles
        - filter/profiles
        - batch
      exporters: [otlp/backend]
```

---

## Next Steps

- **[Processors & Connectors →](processors-connectors.md)** - Available processors for profiles
- **[signal2metric →](signal2metric.md)** - Extract metrics from profiles
- **[Examples →](../examples/debug-output.md)** - See OTTL in action

## Resources

- [OTTL Specification](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/pkg/ottl)
- [Transform Processor](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/processor/transformprocessor)
- [OTTL Functions Reference](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/main/pkg/ottl/ottlfuncs/README.md)