# Objects
Axion has 3 types of data handling structures,
they are inspired by Scala language.

## Class
A usual container of data,
compared by reference in memory,
with known powerful possibilities.

```
# Example:
class Human
    name: String
    surname: String
    age: DateTime

    fn init (self.name, self.surname, self.age): pass

    fn greet: Console.write-line(f"Hello, {name} {surname}!")
```

And, shortened:

```
class Human (name: String, surname: String, age: DateTime)
    fn greet: Console.write-line(f"Hello, {name} {surname}!")
```

### Inheritance:

```
class Student (course: Int, specialty: String) <= Human
    # here, student has name, surname and age,
    # because code declared inheritance from 'Human' class.
    pass
```

**_TODO more concepts_**

## Object
Single instance of it's own definition,
and meant as singleton class.
```
object IdFactory
    [private]
    counter = 0

    fn create => Int:
        counter += 1
        counter
```

## Case class
A lightweight storage of data,
cannot be inherited or polymorphed.

```
case class Point(x: Int, y: Int)
```

case classes are compared by value:

```
point  = Point(1, 2)
point2 = Point(1, 2)
point3 = Point(2, 2)

if point == point2
    Console.write(f"{point} and {point2} are the same.")
else
    Console.write(f"{point} and {point2} are different.")
# Point(1,2) and Point(1,2) are the same.

if point == point3
    Console.write(f"{point} and {point3} are the same.")
else
    Console.write(f"{point} and {point3} are different.")
# Point(1,2) and Point(2,2) are different.
```