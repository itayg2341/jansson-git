# Developer Project Review — Graphite Style

## 1) How to Think About This System

Jansson is a **reference-counted JSON library** where every JSON value is a `json_t` structure with automatic memory management. Think of it as a smart pointer system for JSON data where you increment/decrement references rather than manually allocating/freeing memory.

**Key Mental Models:**
- **Everything is json_t**: All JSON values (objects, arrays, strings, numbers) share a common base type
- **Reference Counting**: `json_incref()` keeps values alive, `json_decref()` releases them
- **Immutable Strings**: String values are internally hashed and shared
- **Single Allocation**: Each json_t value is one malloc'd block

## 2) Codebase Mental Model

```mermaid
graph TD
    A[Your Code] -->|Creates| B[json_t*]
    B -->|References| C[Reference Count]
    B -->|Contains| D[Type Info]
    B -->|Points to| E[Value Data]
    
    F[Memory Management] -->|json_incref| C
    F -->|json_decref| C
    F -->|Ref=0| G[Free Memory]
    
    H[Type System] -->|json_typeof| D
    H -->|json_is_object| D
    H -->|json_is_array| D
    
    classDef user fill:#e0e0e0,stroke:#333
    classDef core fill:#90ee90,stroke:#333
    classDef memory fill:#ffa500,stroke:#333
    
    class A user
    class B,C,D,E core
    class F,G memory
    class H core
```

## 3) Entry Points & Lifecycles

### Common Entry Points
```c
// Parsing JSON
json_t *json_loads(const char *input, size_t flags, json_error_t *error);
json_t *json_load_file(const char *path, size_t flags, json_error_t *error);

// Creating JSON
json_t *json_object(void);
json_t *json_array(void);
json_t *json_string(const char *value);
json_t *json_integer(json_int_t value);
json_t *json_real(double value);

// Serializing JSON
char *json_dumps(const json_t *json, size_t flags);
int json_dump_file(const json_t *json, const char *path, size_t flags);
```

### Typical Lifecycle Pattern
```mermaid
sequenceDiagram
    participant Dev
    participant Jansson
    participant Memory
    
    Dev->>Jansson: json_loads() / json_object()
    Jansson->>Memory: malloc(json_t)
    Jansson->>Dev: json_t* (refcount=1)
    
    loop Use JSON
        Dev->>Jansson: json_object_get() / json_array_get()
        Jansson->>Dev: json_t* (refcount unchanged)
        Dev->>Jansson: json_incref() if storing
    end
    
    Dev->>Jansson: json_decref()
    Jansson->>Memory: free() if refcount=0
```

## 4) Key Modules Explained

### value.c - The Heart of Everything
```c
struct json_t {
    json_type type;           // What kind of JSON value
    volatile size_t refcount; // How many references exist
    // Type-specific data follows immediately
};
```
**Key Functions:**
- `json_delete()`: Internal cleanup when refcount hits 0
- `jsonp_malloc()`: Allocates json_t with type-specific size
- Type checking: `json_is_object()`, `json_is_array()`, etc.

### load.c - JSON Parser
**Responsibilities:**
- Lexical analysis (tokenization)
- Recursive descent parsing
- UTF-8 validation
- Error reporting with line/column info

**Key Pattern:**
```c
// Parser state machine
typedef struct {
    const char *data;
    size_t pos;
    size_t length;
    json_error_t *error;
} lex_t;
```

### dump.c - JSON Generator
**Responsibilities:**
- Recursive serialization
- Formatting options (compact/pretty)
- Number formatting (locale-aware)
- UTF-8 output

### hashtable.c - Object Property Storage
**Why it matters:** Objects use hash tables for O(1) property access
```c
typedef struct hashtable {
    struct bucket *buckets;
    size_t size;      // Number of buckets
    size_t count;     // Number of entries
    double load_factor;
} hashtable_t;
```

## 5) Module Interactions & Dependencies

```mermaid
graph TB
    A[Your Code] -->|Calls| B[Public API]
    B -->|Creates| C[json_t Values]
    C -->|Uses| D[value.c]
    
    E[Parsing] -->|Calls| F[load.c]
    F -->|Creates| C
    F -->|Uses| G[hashtable.c]
    F -->|Uses| H[strconv.c]
    
    I[Serializing] -->|Calls| J[dump.c]
    J -->|Reads| C
    J -->|Uses| H
    
    K[All Operations] -->|Use| L[memory.c]
    
    classDef user fill:#e0e0e0,stroke:#333
    classDef api fill:#87ceeb,stroke:#333
    classDef core fill:#90ee90,stroke:#333
    classDef support fill:#ffa500,stroke:#333
    
    class A user
    class B api
    class C,D core
    class E,F,I,J core
    class G,H,L support
```

## 6) Configuration & Runtime Behavior

### Build-Time Configuration
```c
// jansson_config.h defines
#define JSON_INTEGER_IS_LONG_LONG 1  // or 0
#define JSON_HAVE_ATOMIC_BUILTINS 1  // Thread safety
#define JSON_HAVE_LOCALECONV 1       // Locale support
```

### Runtime Behavior Flags
```c
// Parsing flags
JSON_REJECT_DUPLICATES    // Error on duplicate keys
JSON_DISABLE_EOF_CHECK   // Allow extra data after JSON
JSON_DECODE_ANY          // Allow any JSON value (not just obj/array)

// Dumping flags  
JSON_COMPACT             // No whitespace
JSON_INDENT(n)           // Pretty printing
JSON_SORT_KEYS           // Deterministic output
JSON_ENCODE_ANY          // Allow any value
```

## 7) Developer Guidelines & Pitfalls

### DO: Reference Counting
```c
// CORRECT: Store reference
json_t *obj = json_object();
json_object_set_new(obj, "key", json_string("value"));
// obj now owns the string, no need for separate decref

// CORRECT: Borrow and return
json_t *value = json_object_get(obj, "key");
// Use value, but don't decref unless you incremented
```

### DON'T: Memory Management Mistakes
```c
// WRONG: Double free
json_t *str = json_string("hello");
json_decref(str);
json_decref(str);  // CRASH: Double free

// WRONG: Memory leak
json_t *obj = json_object();
json_object_set(obj, "key", json_string("value"));
// Missing json_decref(obj) - LEAK
```

### DO: Error Handling
```c
json_error_t error;
json_t *root = json_loads(input, 0, &error);
if (!root) {
    fprintf(stderr, "JSON error at line %d: %s\n", 
            error.line, error.text);
    return NULL;
}
```

### DON'T: Type Confusion
```c
// WRONG: Assuming types
json_t *value = json_object_get(obj, "count");
// Don't assume it's an integer - check first!
if (json_is_integer(value)) {
    json_int_t count = json_integer_value(value);
}
```

### Thread Safety Guidelines
```c
// Safe: Read-only operations with atomic builtins
json_t *obj = shared_json_object;
json_t *value = json_object_get(obj, "key");  // Safe

// Unsafe: Modification without synchronization
json_object_set(shared_obj, "key", new_value);  // RACE CONDITION

// Safe: Proper reference counting
json_incref(shared_obj);  // Keep it alive
// Use in thread
json_decref(shared_obj);  // Release when done
```

## 8) Suggested Reading Order

1. **Start Here**: `src/jansson.h` - Understand the public API
2. **Core Concepts**: `src/value.c` - Learn json_t internals
3. **Parsing**: `src/load.c` - See how JSON becomes json_t
4. **Generation**: `src/dump.c` - Understand serialization
5. **Memory**: `src/memory.c` - Allocation strategies
6. **Tests**: `test/api/` - Usage examples

### Key Files to Understand
```
src/jansson.h          # Public API - your starting point
src/jansson_private.h  # Internal structures
src/value.c            # Core json_t implementation
src/load.c             # Parser implementation
src/dump.c             # Serializer implementation
```

### Example Code to Study
```c
// test/api/test_object.c - Object manipulation patterns
// test/api/test_array.c  - Array usage patterns  
// test/api/test_load.c   - Parsing examples
// test/api/test_dump.c   - Serialization examples
```

## 9) Glossary

**json_t**: The universal JSON value type - all JSON values are json_t pointers

**Reference Counting**: Memory management system where values are freed when reference count reaches 0

**json_error_t**: Structure containing error information (line, column, message)

**json_type**: Enum identifying JSON value types (object, array, string, number, boolean, null)

**Stealing**: Pattern where functions "steal" references instead of incrementing them (e.g., `json_object_set_new()`)

**Packing/Unpacking**: Converting between json_t and C data structures using format strings

## 10) Diagram Legend & Severity Key

### Color Coding
- **Gray (#e0e0e0)**: User code/external systems
- **Blue (#87ceeb)**: Public API boundaries
- **Green (#90ee90)**: Core library implementation
- **Orange (#ffa500)**: Memory management layer
- **Purple (#9370db)**: Configuration/build system

### Severity Tags (for error conditions)
- **[CRITICAL]**: Will crash or corrupt memory
- **[HIGH]**: Likely to cause bugs or leaks
- **[MEDIUM]**: May cause issues in edge cases
- **[LOW]**: Style or minor performance issues

### Common Pitfall Markers
- **⚠️**: Memory management danger
- **🔒**: Thread safety concern
- **🐛**: Common bug source
- **✅**: Recommended pattern
