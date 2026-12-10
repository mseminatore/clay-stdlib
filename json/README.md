# stdlib/json

JSON parsing and serialization for Clay.

## Usage

```clay
import("stdlib/json")
```

## Parsing

```clay
// Parse JSON string into Clay objects
obj = Json parse("{\"name\": \"Clay\", \"version\": 1}")
obj get("name")         // "Clay"
obj get("version")      // 1

// Arrays
arr = Json parse("[1, 2, 3]")
arr at(0)               // 1

// Nested structures
data = Json parse("{\"users\": [{\"name\": \"Alice\"}]}")
data get("users") at(0) get("name")   // "Alice"

// All JSON types
Json parse("null")      // nil
Json parse("true")      // true
Json parse("42")        // 42
Json parse("\"hello\"") // "hello"
```

## Serialization

```clay
d = Dict clone
d set("name", "Clay")
d set("version", 1)

Json stringify(d)                // {"name":"Clay","version":1}
Json prettyPrint(d)              // formatted with indentation

// Arrays
Json stringify([1, 2, 3])       // [1,2,3]

// Nested
Json stringify([#{a: 1}])           // [{"a":1}]

// Strings are escaped as JSON needs: quotes, backslashes, control characters
Json stringify("a \"b\"\n")           // "a \"b\"\n"
```

`stringify` raises for a value JSON has no form for (an object of your own, a
block). A float that is `inf` or `nan` becomes `null`, as in JavaScript.

## Errors

`parse` accepts exactly one JSON value (RFC 8259) with whitespace around it,
and raises on anything else, saying what it found and where:

```clay
r = try { Json parse("{\"a\": 1,}") } catch { |e| e message }
r   // Json parse: expected a string key, unexpected '}' at line 1, column 9
```

Integers stay integers; a number with a fraction or exponent (or an integer
beyond 62 bits) is a float. `\uXXXX` escapes, surrogate pairs included, are
decoded to UTF-8. Nesting deeper than 512 levels is refused.

## Methods

| Method | Description |
|--------|-------------|
| `parse(str)` | Parse JSON string into Clay values |
| `stringify(val)` | Serialize Clay value to a compact JSON string |
| `prettyPrint(val)` | Serialize with two-space indentation |

Supported types: `null` ↔ `nil`, `true`/`false` ↔ booleans, numbers, strings, arrays ↔ `Array`, objects ↔ `Dict`.
