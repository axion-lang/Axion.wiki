<h1 align="center">========== Incomplete! ==========</h1>

# Variables
|                                         |                                  |
|-----------------------------------------|----------------------------------|
| `val x = 42`, `val x: Int`              | Immutable value definition       |
| `x = 42`, `x: Int`, `x: Int = 42`       | Short immutable value definition |
| `var x = 42`, `var x: Int`              | Variable definition              |
| `const x = 42`, `const x: Float64 = 42` | Constant value definition        |

# Functions
| Function definition (without body)    |                                          |
|:--------------------------------------|------------------------------------------|
| `fn greet:`                           | No return value, no parameters           |
| `fn greet (name: Str):`               | No return value                          |
| `fn greet (name: Str, surname: Str):` | No return value, multiple parameters     |
| `fn get-response => Str:`             | With return value, no parameters         |
| `fn response (input: Str) => Str:`    | With return value and parameter          |
| `fn makemap<T>(g: T, seq: List<T>):`  | Generic function                         |
| **Lambda (anonymous) function**       |                                          |
| `(arg1: Int, arg2: Int) =>`           | With multiple parameters                 |
| `(1 to 5).map(_ * 2)`                 | With omitted input parameter `_`         |
| `(1 to 5).reduceLeft(_ + _)`          | With 2 positional omitted parameters `_` |
| `(1 to 5).map(x => x * x)`            | With single named input argument `x`     |

# 'match' construction

Simple comparison:
```
digitAsWord = x match
    | 1 => "one"
    | 2 => "two"
    | 3 => "three"
    # ...
    | 9 => "nine"
    | _ => raise ArgumentOutOfRangeError
```

Pattern-matching:
```
alert = notification match
    | Email(email, title, _)     => f"Email from {email} with title: {title}"
    | SMS(number, message)       => f"SMS from {number}! Message: {message}"
    | VoiceRecording(name, link) => f"Voice Recording from {name}! Click to hear it: {link}"
```