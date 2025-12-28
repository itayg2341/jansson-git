# Architect Project Review — Graphite Style

## 1) System Overview

Jansson is a C library implementing JSON parsing, generation, and manipulation with a focus on standards compliance, minimal dependencies, and thread safety. The architecture centers around a unified `json_t` type system with reference counting for memory management.

**Core Architectural Principles:**
- Single allocation model for JSON values
- Reference counting for automatic memory management
- Immutable string values with internal hashing
- Build-time configuration for feature selection
- Platform abstraction through configuration headers

## 2) Repository & Component Map

```mermaid
graph TD
    A[src/] --> B[value.c]
    A --> C[load.c]
    A --> D[dump.c]
    A --> E[memory.c]
    A --> F[strconv.c]
    A --> G[pack_unpack.c]
    A --> H[hashtable.c]
    A --> I[jansson.h]
    A --> J[jansson_private.h]
    
    K[include/] --> L[jansson_config.h.in]
    
    M[test/] --> N[api/]
    M --> O[suites/]
    M --> P[bin/]
    
    classDef core fill:#90ee90,stroke:#333
    classDef header fill:#87ceeb,stroke:#333
    classDef test fill:#e0e0e0,stroke:#333
    
    class B,C,D,E,F,G,H core
    class I,J,L header
    class N,O,P test
```

**Component Responsibilities:**
- **value.c**: Core json_t type system and reference counting
- **load.c**: JSON parsing and lexical analysis
- **dump.c**: JSON serialization and formatting
- **memory.c**: Memory allocation abstraction
- **strconv.c**: String-to-number conversions
- **pack_unpack.c**: Variadic argument packing/unpacking
- **hashtable.c**: Hash table for object properties

## 3) Architecture & Dependencies

```mermaid
graph TB
    subgraph "Public API Layer"
        A[jansson.h]
    end
    
    subgraph "Core Implementation"
        B[value.c]
        C[load.c]
        D[dump.c]
        E[pack_unpack.c]
    end
    
    subgraph "Support Infrastructure"
        F[memory.c]
        G[strconv.c]
        H[hashtable.c]
        I[utf.c]
    end
    
    subgraph "Configuration"
        J[jansson_config.h]
        K[jansson_private.h]
    end
    
    A --> B
    A --> C
    A --> D
    A --> E
    
    B --> F
    B --> H
    C --> G
    C --> I
    D --> G
    E --> B
    
    C --> J
    D --> J
    B --> K
    
    classDef api fill:#87ceeb,stroke:#333
    classDef core fill:#90ee90,stroke:#333
    classDef infra fill:#ffa500,stroke:#333
    classDef config fill:#e0e0e0,stroke:#333
    
    class A api
    class B,C,D,E core
    class F,G,H,I infra
    class J,K config
```

**Dependency Analysis:**
- **Core Dependencies**: value.c is central to all operations
- **Data Flow**: load.c → value.c → dump.c
- **Memory Layer**: All components depend on memory.c
- **Configuration**: Build-time headers affect all components

## 4) Execution Flows

### JSON Parsing Flow
```mermaid
sequenceDiagram
    participant App
    participant API
    participant Load
    participant Lexer
    participant Value
    participant Memory
    
    App->>API: json_loads()
    API->>Load: json_loads_callback()
    Load->>Memory: jsonp_malloc()
    Load->>Lexer: lex_scan()
    loop Token Processing
        Lexer->>Load: token type
        Load->>Value: jsonp_xxx_value()
        Value->>Memory: jsonp_malloc()
    end
    Load->>API: json_t result
    API->>App: return value
```

### JSON Generation Flow
```mermaid
sequenceDiagram
    participant App
    participant API
    participant Dump
    participant Value
    participant Strconv
    
    App->>API: json_dumps()
    API->>Dump: json_dump_callback()
    Dump->>Value: jsonp_dump_func()
    loop Value Iteration
        Value->>Dump: type-specific dump
        alt Numeric Type
            Dump->>Strconv: jsonp_dtostr()
        end
        Dump->>Dump: append to buffer
    end
    Dump->>API: formatted string
    API->>App: return string
```

## 5) Data Flow & State Model

```mermaid
graph LR
    A[JSON Text] -->|Parse| B[json_t Structure]
    B -->|Manipulate| C[Modified json_t]
    C -->|Serialize| D[JSON Text]
    
    B --> E[Reference Count]
    B --> F[Type Information]
    B --> G[Value Data]
    
    subgraph "json_t Internal"
        B
        E
        F
        G
    end
    
    classDef external fill:#e0e0e0,stroke:#333
    classDef internal fill:#90ee90,stroke:#333
    
    class A,D external
    class B,C,E,F,G internal
```

**json_t Structure Breakdown:**
```c
struct json_t {
    json_type type;           // 8 JSON types
    volatile size_t refcount; // Thread-safe reference count
    // Type-specific data follows
};
```

**Memory Layout:**
- **Header**: Common json_t structure (type + refcount)
- **Payload**: Type-specific data (string, number, array, object)
- **Allocation**: Single malloc per json_t value

## 6) Configuration & Environment Model

```mermaid
graph TD
    A[CMake Build] -->|Generates| B[jansson_config.h]
    C[Autotools Build] -->|Generates| B
    
    B -->|Defines| D[JSON_INTEGER_IS_LONG_LONG]
    B -->|Defines| E[JSON_HAVE_LOCALECONV]
    B -->|Defines| F[JSON_HAVE_ATOMIC_BUILTINS]
    B -->|Defines| G[JSON_HAVE_SYNC_BUILTINS]
    
    D -->|Affects| H[Integer Type Selection]
    E -->|Affects| I[Locale-dependent Parsing]
    F -->|Affects| J[Thread Safety]
    G -->|Affects| J
    
    classDef build fill:#87ceeb,stroke:#333
    classDef config fill:#e0e0e0,stroke:#333
    classDef impact fill:#90ee90,stroke:#333
    
    class A,C build
    class B config
    class D,E,F,G config
    class H,I,J impact
```

**Key Configuration Options:**
- **Integer Size**: `long` vs `long long` support
- **Thread Safety**: Atomic built-in availability
- **Locale Support**: Locale-aware number parsing
- **Windows Support**: Platform-specific integer formatting

## 7) Deployment & Runtime Topology

```mermaid
graph TB
    subgraph "Application Process"
        A[Application Code]
        B[Jansson Library]
        C[Standard C Library]
    end
    
    subgraph "System Libraries"
        D[libc.so/dll]
        E[libm.so/dll]
    end
    
    A -->|Static/Dynamic Link| B
    B -->|Dynamic Link| D
    B -->|Dynamic Link| E
    
    F[Build System] -->|Configure| G[Feature Detection]
    G -->|Enables| H[Thread Safety]
    G -->|Configures| I[Integer Size]
    
    classDef app fill:#e0e0e0,stroke:#333
    classDef lib fill:#90ee90,stroke:#333
    classDef sys fill:#ffa500,stroke:#333
    classDef build fill:#87ceeb,stroke:#333
    
    class A app
    class B lib
    class C,D,E sys
    class F,G build
    class H,I config
```

**Deployment Models:**
- **Static Linking**: Embedded systems, single-binary deployments
- **Dynamic Linking**: System-wide shared library
- **Package Managers**: Linux distributions, Homebrew, vcpkg

## 8) Architectural Risk Observations (All Severities)

### Critical Risks
*None identified*

### High Risks

**Reference Counting Race Conditions [HIGH]**
```mermaid
graph TD
    A[Thread 1: json_incref] -->|Read| B[refcount=1]
    C[Thread 2: json_decref] -->|Read| B
    C -->|Write| D[refcount=0]
    D -->|Free| E[Memory Deallocation]
    A -->|Write| F[refcount=2]
    
    G[Result] -->|Crash| H[Use After Free]
    
    classDef risk fill:#ff6b6b,stroke:#333
    classDef normal fill:#90ee90,stroke:#333
    
    class A,C normal
    class B,D,F normal
    class E,H risk
    class G risk
```

**Mitigation**: Requires atomic operations or explicit synchronization

### Medium Risks

**Error Handling Inconsistencies [MEDIUM]**
- Some functions return NULL on error, others return -1
- Error information not consistently propagated
- Memory cleanup paths may skip error reporting

**API Surface Complexity [MEDIUM]**
- 50+ public functions create cognitive load
- Multiple ways to accomplish similar tasks
- Type-specific functions vs. generic operations

### Low Risks

**Code Comment Coverage [LOW]**
- Internal functions lack comprehensive documentation
- Complex algorithms (UTF-8 validation) need more explanation

**Test Coverage Gaps [LOW]**
- Limited thread safety testing
- Edge cases in number parsing under-tested
- Memory failure scenarios not exhaustively tested

## 9) Diagram Legend & Severity Key

### Color Coding
- **Gray (#e0e0e0)**: User/External components
- **Blue (#87ceeb)**: API/Interface layers
- **Green (#90ee90)**: Core business logic
- **Orange (#ffa500)**: Infrastructure/dependencies
- **Purple (#9370db)**: Build/configuration

### Severity Tags
- **[CRITICAL]**: System-threatening architectural flaws
- **[HIGH]**: Significant architectural concerns requiring attention
- **[MEDIUM]**: Notable issues with manageable impact
- **[LOW]**: Minor architectural improvements

### Component Relationships
- **Solid arrows**: Direct function calls
- **Dashed arrows**: Configuration/compile-time dependencies
- **Bidirectional**: Mutual dependencies or data flow
