# Some examples

### FizzBuzz

```
# Target: C#
fizz-buzz(1, 100)

@static fn fizz-buzz (start: int, end: int)
    for i in start..end
        s = ""
        if i % 3 == 0
            s = "Fizz"
        elif i % 5 == 0
            s = "Buzz"
        if s == ""
            s = i.ToString()
        Console.write-line(s)
```

### Bisection

```coffeescript
# finds where the function becomes 0 in range using bolzano
fn bisection (func: double -> double, start: double, end: double) -> double
    if func(start) == 0
        return start
    elif func(end) == 0
        return end
    # if none of range start/end are root and they are both positive or negative.
    elif func(start) * func(end) > 0
        new Exception("couldn't find root in specified range.") |> throw
    else
        mid = start + (end - start) / 2
        # until we achieve precise equals to 10^-7
        while Math.Abs(start - mid) > 10 ** -7
            if func(mid) == 0
                return mid
            elif func(mid) * func(start) < 0
                end = mid
            else
                start = mid
            mid = start + (end - start) / 2
        return mid

# example function
fn f (x: double) -> double
    return x ** 3 - 2 * x - 5

Console.write-line(bisection(f, 0, 10))
```

### Christmas tree in console
Early version, doesn't use macros and other extensions.
Next version 'll be shorter.

```
# Target: C#
h = 10
x = 2
y = 2

decorations = "@*+0O"
rnd = new Random()

Console.WriteLine("".PadRight(y, `\n`))

# Level 1:
# Tree head - a star.
treeSpaces = h
Console.ForegroundColor = ConsoleColor.Red
Console.WriteLine("".PadRight(x + treeSpaces, ` `) + "*")
levelWidth = 1
treeSpaces--
lastWasDecor = false

# Levels 2 to n-1:
# Tree layers
while levelWidth < h
    treeLevelHeight = 1 if levelWidth == 1 or levelWidth == h - 1 else 2
    k = 0
    while k < treeLevelHeight
        # Leading whitespaces (X position + tree alignment)
        Console.Write("".PadRight(x + treeSpaces, ` `))
        # Left side /////
        r = 0
        while r < levelWidth
            if rnd.Next(5) == 0 and not lastWasDecor
                Console.ForegroundColor = ConsoleColor.Cyan;
                Console.Write(decorations[rnd.Next(decorations.Length)])
                lastWasDecor = true
            else
                Console.ForegroundColor = ConsoleColor.DarkGreen;
                Console.Write("/")
                lastWasDecor = false
            r++

        Console.ForegroundColor = ConsoleColor.DarkGreen;
        # Thin stem
        Console.Write("|")
        # Right side \\\\\
        r = 0
        while r < levelWidth
            if rnd.Next(5) == 0 and not lastWasDecor
                Console.ForegroundColor = ConsoleColor.Cyan;
                Console.Write(decorations[rnd.Next(decorations.Length)])
                lastWasDecor = true
            else
                Console.ForegroundColor = ConsoleColor.DarkGreen;
                Console.Write("\\")
                lastWasDecor = false
            r++

        Console.WriteLine()
        k++

    levelWidth++
    treeSpaces--

Console.ForegroundColor = ConsoleColor.DarkYellow;

# Stem below the tree
stemWidth: int = h / 3
if stemWidth % 2 == 0
    stemWidth++

stemHeight: int = 1 + h / 8
stemSpaces: int = levelWidth - stemWidth / 2

l = 0
while l < stemHeight
    Console.Write("".PadRight(x + stemSpaces, ` `))
    Console.Write("".PadRight(stemWidth, `|`))
    Console.WriteLine()
    l++
```