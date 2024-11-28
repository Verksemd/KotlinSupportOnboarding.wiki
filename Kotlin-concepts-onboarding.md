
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

```kotlin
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
```

Object:

```kotlin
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

```kotlin
fun printInfo(value: Any) {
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
Is or !Is 
Runtime check:
```kotlin
fun main() {
   val a: Any = "Hello"
   printLength(a)       //Output: 5
   printLength(1)       //Output: Not a string
}

fun printLength(obj: Any) {
   if(obj is String) {
       println(obj.length) // obj is automatically implicitly casted(smartcasted) to String
   } else {
       println("Not a string")
   }
}
```

In Kotlin, type casting can be done both upwards (upcasting) and downwards (downcasting) in the type hierarchy.

1. Upcasting

Upcasting is the process of casting an object from a more specific type to a more general one. In Kotlin, this is always safe because every type (except Nothing) is a subtype of Any, the most general type in the language.

When you cast an object to a more general type, you lose access to specific methods and properties that are available on the more specific type. However, this can be useful when you want to treat objects in a uniform way, even if they are of different specific types.

```kotlin
open class Animal
class Dog : Animal()
class Cat : Animal()

fun main() {
    val dog: Dog = Dog()
    val animal: Animal = dog // upcasting: Dog becomes Animal

    // animal cannot use Dog-specific methods
}
```
Here, Dog (the more specific type) is cast to Animal (the more general type). 
This works without any issues, and it's a safe cast because every Dog is an Animal.

2. Downcasting

Downcasting is the process of casting an object from a more general type to a more specific one. Unlike upcasting, this can be unsafe because not every object that is an instance of a general type can be cast to a more specific type. For example, an object of type Animal might not be a Dog but could be a Cat or another class.

To prevent runtime errors, Kotlin provides two ways to perform downcasting:

as — for unsafe downcasting. If the cast is not possible, a ClassCastException is thrown.
as? — for safe downcasting. If the cast is not possible, null is returned instead of throwing an exception.

Example with as (unsafe casting):
```kotlin
open class Animal
class Dog : Animal()
class Cat : Animal()

fun main() {
    val animal: Animal = Dog()  // animal is actually a Dog

    val dog = animal as Dog  // Casting Animal to Dog
    println(dog)  // Works because animal is a Dog

    // val cat = animal as Cat  // Error: ClassCastException at runtime
}
```
Casting animal as Dog works fine because animal is actually a Dog.
However, casting animal as Cat would throw a ClassCastException at runtime, because Dog and Cat are not interchangeable types.


Example with as? (safe casting):
```kotlin
open class Animal
class Dog : Animal()
class Cat : Animal()

fun main() {
    val animal: Animal = Dog()  // animal is actually a Dog

    val dog = animal as? Dog  // Safe casting: Animal to Dog
    println(dog)  // Works, returns the Dog object

    val cat = animal as? Cat  // Safe casting, returns null
    println(cat)  // null, because animal is not a Cat
}
```
The cast to Dog works and returns the Dog object.
The cast to Cat safely returns null, because animal is not a Cat.

Upcasting is commonly used when you need to work with objects at a more general level, such as in collections of objects of a common base type. Upcasting (casting up the hierarchy) is always safe, and the compiler allows this without additional checks.
Downcasting is used when you are sure that an object is actually an instance of a more specific type and you need to access methods that are only available in that specific type. Downcasting (casting down the hierarchy) can be unsafe and requires an explicit type check (such as using is), or safe casting with as? to avoid runtime exception


## “To perform a runtime check that identifies whether an object conforms to a given type, use the is operator or its negated form !is”
Why is it a runtime check? 

In Kotlin, type checks with is are done at runtime because the exact type of an object (e.g., Any, polymorphic types, or generics) may not be known at compile time. This is especially true when working with dynamic objects, polymorphism, or generic types, where the actual type is determined during program execution.

Compile-time checks are not possible because the type information may depend on runtime data. For example, when using Any, the compiler cannot determine the concrete type of an object beforehand. Similarly, with polymorphism, the type is not fully resolved until the object is instantiated. In generics, the type parameter is only known at runtime, making it impossible to check the specific type at compile time.


polymorphic type checks are done at runtime because the actual type of an object is determined when the program runs, not at compile time.

```kotlin
open class Animal
class Dog : Animal()
class Cat : Animal()

fun checkAnimal(animal: Animal) {
    if (animal is Dog) println("It's a Dog")
    else if (animal is Cat) println("It's a Cat")
}

fun main() {
    val animal: Animal = Dog()  // Type is determined at runtime
    checkAnimal(animal)  // Output: It's a Dog
}
```
The exact type (Dog or Cat) of animal is unknown at compile time. The check with is happens at runtime, when the type is determined based on the actual object.

An example with generics which shows why it is unable to know the type at compile time (plus read about **Type erasure**):
```kotlin
fun <T> checkType(obj: T) {
    if (obj is String) {
        println("It's a String")
    } else {
        println("It's not a String")
    }
}

fun main() {
    val str: Any = "Hello"
    val num: Any = 42

    checkType(str)  // Output: It's a String
    checkType(num)  // Output: It's not a String
}
```



## Inline functions
```kotlin
fun main() {
    foo(
        buzz()
    )
}


fun foo(x: String): String {
    return ""
}

fun buzz(): String {  //try to run the code and look at the stacktrace. Then add 'inline' for buzz and try to run the code again and look at the stacktrace again.
    printStackTrace()
    return ""
}

fun printStackTrace() {
    val stackTraceElements = Thread.currentThread().stackTrace
    stackTraceElements.forEach { element ->
        println(element)
    }
}
```
## **Google: use cases for inline functions.**


## Control flow (if, when, for/while, try/catch, continue, break, return), Return to labels, 

if:
```
val number = 10
if (number > 0) {
    println("Positive number")
} else {
    println("Non-positive number")
}
```

if as one-liner:
```
val result = if (number > 0) "Positive" else "Non-positive"
println(result)
```

when (similar to switch):
```
val day = 3
val dayName = when (day) {
    1 -> "Monday"
    2 -> "Tuesday"
    3 -> "Wednesday"
    else -> "Invalid day"
}
println(dayName)
```

when without a parameter:
```
val number = 15
when {
    number in 1..10 -> println("Between 1 and 10")
    number > 10 -> println("Greater than 10")
    else -> println("Invalid number")
}
```

loops:
```
for (i in 1..5) {
    println(i)
}

val numbers = listOf(1, 2, 3)
for (num in numbers) {
    println(num)
}
```

while:
```
var count = 1
while (count <= 5) {
    println(count)
    count++
}
```

do-while:
```
var count = 1
do {
    println(count)
    count++
} while (count <= 5)
```

break / continue:
```
for (i in 1..10) {
    if (i == 3) {
        continue
    }

    if (i == 5) {
        break
    }
    println(i)
}
```

return:
```
fun checkNumber(number: Int): String {
    if (number <= 0) return "Invalid number"
    return "Valid number"
}
println(checkNumber(-1))  // Output: Invalid number
```

throw (explicit exception):
```
fun validateNumber(num: Int) {
    if (num < 0) {
        throw IllegalArgumentException("Num can not be < 0")
    }
    println("Num: $num")
}
```


try-catch-finally:
```
fun readFile(filePath: String) {
    val file = try {
        File(filePath).bufferedReader()
    } catch (e: FileNotFoundException) {
        println("File not found")
        return
    } finally {
        println("Closing the resource")  //this block will be executed always
    }
//reading the file
    
}
```


## Exceptions (Throwable)

class Throwable

https://kotlinlang.org/docs/exceptions.html#exception-hierarchy

```kotlin
class MyCustomException(message: String) : Exception(message)

fun main() {
    throw MyCustomException("This is a custom exception")
}
```

## Checked(by compiler if the declaration has exception) and unchecked exceptions (there are no checked exceptions in Kotlin)
In comparison to Java, in Kotlin no need to specify that function will return an exception. You can use try-catch. You can throw the exception if you need.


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
```kotlin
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

Type checks with generics cannot be done at compile-time due to type erasure. This means that the actual type of a generic parameter (T) is not preserved after compilation.

```kotlin
fun <T> checkType(obj: T) {
    if (obj is String) {
        println("It's a String")
    } else {
        println("It's not a String")
    }
}

fun main() {
    val str: Any = "Hello"
    checkType(str)  // Runtime check
}
```
At runtime, the actual type of T (e.g., String) is determined, but during compile-time, the compiler has no knowledge of the specific type of T, making type checks like obj is String impossible at compile-time.


## Advanced: Functional (SAM) interfaces


## Advanced: Mangling﻿

## Advanced: Lambdas
Kotlin's type inference is our best friend

```kotlin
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
```kotlin
interface Base {
    fun print()
}

class BaseImpl(val x: Int) : Base {
    override fun print() { print(x) }
}

class Derived(b: Base) : Base by b

fun main() {
    val base = BaseImpl(10)
    Derived(base).print()
}
```
## Advanced: Delegated properties

## Multiplatform

## toString(), equals() and hashCode()
```kotlin
fun main() {

    // Simple Foo class
    println("Simple Foo class")
    val a = Foo("Hello")
    val b = Foo("Hello")
    println(a) //Foo@7530d0a  as it uses standard 'toString' realization. So there are two different objects in memory: 'a' and 'b'.
    println(b) //Foo@27bc2616
    println(a == b) //false   here 'equals' method is used. As objects are compared by link which is unique.
    println(a.equals(b))  //false
    println(a.hashCode())  //122883338
    println(b.hashCode())  //666641942
    println(a.hashCode() == b.hashCode())

    println(a === b) //false   here the comparison is done by link too.
    println()



    // Simple Foo class with overridden 'toString'
    println("Simple Foo class with overridden 'toString'")
    val a1 = FooWithOverridenToString("Hello")
    val b1 = FooWithOverridenToString("Hello")
    println(a1) //FooWithOverridenToString(param='Hello')
    println(b1) //FooWithOverridenToString(param='Hello')
    println(a1 == b1) //false
    println(a1.equals(b1))  //false
    println(a1.hashCode())  //1198108795
    println(b1.hashCode())  //214126413
    println(a1.hashCode() == b1.hashCode())  //false

    println(a1 === b1) //false
    println()


    // Simple Foo class with overridden 'toString', 'equals' and 'hashCode'
    println("Simple Foo class with overridden 'toString', 'equals' and 'hashCode'")
    val a2 = FooWithOverridenToStringEqualsAndHashcode("Hello")
    val b2 = FooWithOverridenToStringEqualsAndHashcode("Hello")
    println(a2) //FooWithOverridenToStringEqualsAndHashcode(param='Hello')
    println(b2) //FooWithOverridenToStringEqualsAndHashcode(param='Hello')
    println(a2 == b2) //true
    println(a2.equals(b2))  //true
    println(a2.hashCode())  //69609650
    println(b2.hashCode())  //69609650
    println(a2.hashCode() == b2.hashCode())  //true

    println(a2 === b2) //false
    println()


    // Simple Foo data class
    println("Simple Foo data class")
    val a3 = FooDataClass("Hello")
    val b3 = FooDataClass("Hello")
    println(a3) //FooDataClass(param='Hello')
    println(b3) //FooDataClass(param='Hello')
    println(a3 == b3) //true
    println(a3.equals(b3))  //true
    println(a3.hashCode())  //69609650
    println(b3.hashCode())  //69609650
    println(a3.hashCode() == b3.hashCode())  //true

    println(a3 === b3) //false
    println()
    

}



class Foo(val param: String)

class FooWithOverridenToString(val param: String) {
    override fun toString(): String {
        return "FooWithOverridenToString(param='$param')"
    }
}

class FooWithOverridenToStringEqualsAndHashcode(val param: String) {
    override fun toString(): String {
        return "FooWithOverridenToStringEqualsAndHashcode(param='$param')"  //not you can select Implement OR Override. If select override, then no usefull realization will be provided. Just only mocks.
    }

    override fun equals(other: Any?): Boolean {
        if(this === other) return true
        if(javaClass != other?.javaClass) return false

        other as FooWithOverridenToStringEqualsAndHashcode

        return param == other.param
    }

    override fun hashCode(): Int {
        return param.hashCode()
    }

}

data class FooDataClass(val param: String)

```
