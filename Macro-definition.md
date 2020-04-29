### Macro is the preferred way of adding new syntax to language.

Let's start by example:
```
macro post-condition-loop ('do', scope: Scope, ('while' | 'until'), condition: Infix)
    if syntax[2] == 'while'
        condition = {{ not $condition }}
    
    return {{
        while true {
            $scope
            if $condition {
                break
            }
        }
    }}
```

This is a definition for commonly known `do-while` (& `do-until`) statement.

### Main parts of macro

- Name (`post-condition-loop`, right after `macro` keyword).<br>
This name can be used to directly import it from some module.

- Syntax definition (goes right after name, the `('do', ..., condition: Infix)` part).<br>
For a detailed explanation, please refer to [Macro syntax definition]() page.

- Macro expansion logic (indented block right after name and syntax).<br>
Describes how macro should be processed and converted to regular code during compilation.

As you can see, first comes an `if` statement.
It compares, if macro reference found in code uses `while` keyword, and not `until` one.<br>
`syntax` is a special collection-variable that maps each matched macro syntax part with 0-based index.<br>
(e. g., if you write `do { print(x) } until y`, `syntax` will contain these elements:
```
0 - keyword   - 'do'
1 - block     - { print(x) }
2 - keyword   - 'until'
3 - condition - y
```
Also, each syntax element can be accessed by it's name, if it is specified (`block`, `condition`).<br>
As you can see below, `condition` is reassigned to a new value, `{{ not $condition }}`.<br>

This double-braced expression is known as "code quote".

### Code quotes & "unquotes"

"Quote" means that this piece of code is a regular object (just like `new Car()`, etc in other languages).<br>
This is a main idea of "[code as data](https://en.wikipedia.org/wiki/Code_as_data)" concept (also known as "homoiconicity") — you can treat code piece as an object, and directly change it's properties.<br>

Here, we replaced the old value of `condition` with a new one — unary expression with `not` operator.<br>
(Internally, compiler represents it as `new UnaryExpr(TokenType.OpNot, condition)`, this is better explained in [Compiler architecture]() section).

`$` operator (named `unquoted code`) is a reverse for `{{}}` — it dereferences code object to it's value. You must use it in `code quote` expressions if you reference some object defined outside the quote.

So, the piece `condition = {{ not $condition }}` means — take the `condition` expression reference, and replace it with boolean-negative expression.

Last part of macro is a `return` statement. Macro should always return a code quote — it will be "injected" in place of macro usage.<br>
(Please note, that code quotes always use braces in scopes, because indentation syntax is not supported inside any brackets, you can read more in [Scopes syntax](Scopes) page.)

### Macro vs Function

Some people may ask _"What's the difference between 'function' and 'macro'?"_

That's the main differences:

_**Macro**_ is a "syntax transformation", and it's expansion is performed at compile time.
Macro has no specific 'invocation syntax' - when you write some custom syntax in your code, it can match to appropriate macro.

_**Function**_ is a set of instructions that can be reused multiple times. It's evaluation is performed at runtime.
Function usually has one consistent invocation syntax: `func_name(arg1, arg2, etc)`.

### To complete the explanation, look at the example result of macro expansion process
Original
```
for i = 0, i < 10, i++
	Console.WriteLine(i)
```
Result
```
i = 0
while i < 10
    Console.WriteLine(i)
    i++
```