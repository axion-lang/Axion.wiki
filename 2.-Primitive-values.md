| Number literal             | Example        |
|----------------------------|----------------|
| Int                        | `42`, `-28`    |
| Big int                    | `987654321L`   |
| Unsigned 8-bit int         | `321_u8`       |
| Complex (real=0, imag=15j) | `15j`          |
| 64 bit float               | `42.0`, `6e10` |
| 32 bit float               | `8.22_f32`     |

| String literal          | Example                                            |
|-------------------------|----------------------------------------------------|
| Simple                  | `"Hello!"`, `'Hello!'`                             |
| Multiline               | `"""Hello!"""`, `'''Hello!'''`                     |
| Formatted               | `f"interpolated {value}"`, `f'{value1}, {value2}'` |
| With special characters | `"special: \a\b\f\r\n\0"`, `'\t\t\t'`              |
| Raw                     | `r"raw symbols: \a\f\r\n\0"`, `r'\r\n'`            |

| Primitive                             | Example                                                          |
|---------------------------------------|------------------------------------------------------------------|
| Boolean                               | `true`, `false`                                                  |
| Strings                               | `"Hello, World!"`, `'Hello, World!'`                             |
| Characters                            | `` `a` ``, `` `\n` ``, `` `あ` ``                                |
| Addition                              | `31 + 44.3`                                                      |
| Division/Multiplication               | `3.1416 / 23 * 36.6`                                             |
| Exponentiation                        | `33.2 ** 2`, `2 ** 8.5`                                          |
| Ranges                                | `1..10`, `1...5`                                                 |
| String concatenation                  | `"Hello " + 'World'`                                             |
| Comparison                            | `>`, `<`, `>=`, `<=`                                             |
| Boolean operations                    | `not`, `and`, `or`                                               |
| Reference, Structural (deep) equality | `===`, `==`                                                      |
| Lists                                 | `[*1, 2, 3*]`                                                    |
| Arrays                                | `[1, 2, 3]`                                                      |
| Indexers                              | `array[1]`, `list[1..5]`, `map["key"]`                           |
| Comments                              | <code>#&#124; Multiline &#124;#</code>, <code># One line </code> |

# Incomplete

| Collection type | Initializer syntax                                           |
|-----------------|--------------------------------------------------------------|
| Array           | `x = int[5]`                                                 |
|                 | `x = { 1, 2, 3, 4, 5 }`                                      |
|                 | `x = int { 1, 2, 3, 4, 5 }`                                  |
| Matrix          | `x = int[3, 2]`                                              |
|                 | `x = { {1, 2}, {3, 4}, {5, 6} }`                             |
|                 | `x = int { {1, 2}, {3, 4}, {5, 6} }`                         |
| List            | `x = int[*]`                                                 |
|                 | `x = int* { 1, 2, 3, 4, 5 }`                                 |
| Map             | `x = { int, str }`                                           |
|                 | `x = { 1: "Text1", 2: "Hello, world!", 55: "Other string" }` |