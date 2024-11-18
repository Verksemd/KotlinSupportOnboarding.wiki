
## Numbers(Byte, Short, Int, Long) (UByte, UShort, UInt, ULong)
https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-number/

## Booleans and operations (||, &&, !)
https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/

## Char
https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-char/

## String
https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/

## Arrays
https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/

## Collections (List, Set, Map)
https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/
https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-mutable-collection/

## Iterable:
https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-iterable/#kotlin.collections.Iterable


## Primitive types
In Kotlin, primitive types are represented by wrapper classes that are compiled into corresponding JVM primitive types. This allows for the advantages of primitive types (e.g., int, double) to be used for performance optimization while providing additional functions and methods that make their usage more convenient.
When Kotlin code is compiled for the JVM, numbers such as Int and Double are compiled into JVM primitive types (int, double), which ensures performance comparable to Java.


## PrimitiveArrays
([BooleanArray](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean-array/), [IntArray](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int-array/), etc) https://kotlinlang.org/docs/arrays.html#primitive-type-arrays

## Final class
It is a class that cannot be inherited. In Kotlin, all classes are final by default unless explicitly specified otherwise. This means that subclasses cannot be created from them.To make a class inheritable, it needs to be opened (by adding the open modifier). This is used to protect a class from being inherited.


## “Static” Companion objects and Object declarations
`"Static" objects
Companion object:
```
class Example {
    companion object {
        fun printMessage() {
            println("Hi from companion object")
        }
    }
}

fun main() {
    Example.printMessage()
}

Object:
object Singleton {
    fun showMessage() {
        println("Hi from singleton.")
    }
}

fun main() {
    Singleton.showMessage()
}
```

// Try to use Kotlin static objects from Java via @JvmStatic annotation`


## Any
It is a universal base type from which all other classes inherit. It is similar to Object in Java but has certain differences and additional features. In Kotlin, types such as Int, String, List, and any user-defined type inherit from Any.

``` fun printInfo(value: Any) {
    when (value) {
        is String -> println("Value is String: ${value.length}")
        is Int -> println("Value is Int: ${value * 2}")
        else -> println("Value is: ${value::class.simpleName}")
    }
}

fun main() {
    printInfo("Hello")
    printInfo(42)
    printInfo(3.14)
}
```

## Nothing
https://kotlinlang.org/docs/exceptions.html#the-nothing-type
It is a special type in Kotlin that indicates a function or expression never completes its execution normally. It is used to represent a function that always throws an exception or terminates the program.
Nothing is often used in the following situations:
Functions that always throw exceptions (e.g., throw, error).
Functions that permanently stop execution (e.g., program termination).
As a subtype of any other type, allowing it to be used in places where any type is required.


## Unit
The equivalent of void in Java, it does not return anything. An object of type Unit can be created (kotlin.Unit). It is often used in functional programming.
Examples are added to the main Onboarding Excel table (Sheet2)


## Smartcasts (is, as(unsafe), as?(safe))
Add more examples.

“To perform a runtime check that identifies whether an object conforms to a given type, use the is operator or its negated form !is”
Why is it a runtime check? Discuss

## Inline functions
Examples are added to the main Onboarding Excel table (Sheet2)

Control flow (if, when, for/while, try/catch, continue, break, return), Return to labels, Exceptions (Throwable)


## Checked(by compiler if the declaration has exception) and unchecked exceptions (there are no checked exceptions in Kotlin)
NullPointerException
ArrayIndexOutOfBoundsException

## Packages and imports.

## Classes, constructors.
## Class members (constructors, init blocks, functions, properties, nested and inner classes, objects)
## Abstract classes
## Companion objects.

## Inheritance
## Overriding methods, properties

## Getters and setters

## Backing fields
## Backing properties﻿

## Constants
## Lazy properties

## Interfaces

## Visibility modifiers

## Extension functions

## Data classes
## Data classes and destructuring declarations

## Pair, Triple

## Enums
## Anonymous classes

## Inline value classes

## Object declaration

## Typealiases

## Functions

## Operator overloading

## Nullability

## Equality

## This
``` 
class Bar {
    val a = 1
    fun foo (){}

    val b = this.foo()  //access to foo()  (Bar.foo())
    val c  = this.a      //access to a      (Bar.a)
}
//===============================

class Person(val name: String) {
    fun newName(name: String) {
        println("Local parameter name: $name") //access to name parameter inside newName
        println("Property name: ${this.name}")  //access to Person.name
    }
}

fun main() {
    Person("Bob").newName("Alice")
//    output
//    Local parameter name: Alice
//    Property name: Bob
}
```

## Annotations

## Destructuring declarations


## Advanced: Reflection
## Advanced: Generics
## Advanced: Generics, Variance
## Advanced: Generics, Star projection
## Advanced: Generics, Type erasure

## Advanced: Functional (SAM) interfaces
`fun interface KRunnable {`
   `fun invoke()`
`}`

## Advanced: Mangling﻿

## Advanced: Lambdas
```
lambda. 

Kotlin type inference is our best friend

() -> Unit
fun main() {
    val a = {}
    val a: () -> Unit = {}
}

-----

() -> Int
(Int, Int) -> Int

------

fun main() {
    val simpleLambda = { a: Int -> a + 1 }
    println(simpleLambda(1))
    println(simpleLambda(5))

    val square = { x: Int -> x * x }
    println(square(2))
    println(square(4))

    val thirdLambda: (Int) -> Int = { it + 100 }
    println(thirdLambda(10))
}

------

fun main() {

    val sum: (Int, Int) -> Int = { a, b -> a + b }
    val minus: (Int, Int) -> Int = { a, b -> a - b }
    val mult: (Int, Int) -> Int = { a, b -> a * b }

    val result1 = sum(3, 5)
    val result2 = minus(3, 5)
    val result3 = mult(3, 5)
    println("Sum: $result1")  // 8
    println("Min: $result2")  // -2
    println("Mult: $result3")  // 15

    fun evaluate (a: Int, b: Int, ev: (Int, Int) -> Int): Int {
        return ev(a, b)
    }

    println(evaluate(3, 5, sum))
    println(evaluate(3, 5, minus))
    println(evaluate(3, 5, mult))

    fun evaluate2 (a: Int, b: Int, ev: (Int, Int) -> Int) = ev(a, b)
    println(evaluate(10, 5, mult))

}

------

fun ourFunction(parameter: () -> Unit) {
    println("Phase 1: Start of operation")
    parameter()
    println("Phase 3: Stop of operation")
}

fun main() {
    ourFunction {
        println("Phase 2: Action from the parameter inside function")
    }
}
```
## Advanced: DSL
## Advanced: Async programming
## Advanced: Coroutines
## Advanced: Delegation (Small example is added, need more)
## Advanced: Delegated properties

## Multiplatform``