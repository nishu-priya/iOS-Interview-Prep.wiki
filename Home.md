# Resources
1. https://docs.swift.org/swift-book/documentation/the-swift-programming-language - Theory
2. https://developer.apple.com/tutorials/develop-in-swift/welcome-to-develop-in-swift-tutorials - Practice along
3. https://developer.apple.com/tutorials/app-dev-training/building-a-network-test-client - Practice along for networking
4. https://medium.com/compass-true-north/a-conceptual-guide-to-auto-layout-e41d7a0c4c2b - Autolayout in UIKit imp resource

## What is Optional in Swift?
Optional is a generic type which represents either a value or the absence of a value.

     var foo: Optional<Int> 
     
Here foo can either be an integer value or nil value.
The above declaration can also be represented using **?** operator as below: 

     var foo: Int?

## What do you like about Swift?

Well I have worked with languages like Objective C, Typescript in my professional career and not to mention C, C++ and Java during college time. If I have to draw comparisons between these:

1. C, C++ are very low level language
2. Java and Objective C are very verbose
3. I do find a lot of similarities in TypeScript and Swift in the way they are both being written. Some things which makes Swift better is that enums, protocols and generics and value types are very powerful in Swift, which are not as vast in TypeScript.
Also, Swift has lesser chances of producing unexpected error as it provides more type safety than typescript. Also Swift has lesser changes of producing race condition issues as compared to Typescript. Typescript is very much prone to race conditions especially when working with bridges.   

## What is a tuple?
A tuple an advanced type which is used to group multiple values together. 

https://docs.swift.org/swift-book/documentation/the-swift-programming-language/thebasics#Tuples

## What is Generics? Write an example code.
Generics are a way to write code which will work for multiple types.

Generic Functions Example:


     func swapTwoValues<T>(_ a: inout T, _ b: inout T) {
         let temporaryA = a
         a = b
         b = temporaryA
     }


Generic Type Example:

    struct Stack<T> {
        private var elements: [T] = []
        mutating func push(_ element: T) {
            elements.append(element)
        }
        mutating func pop() -> T? {
            return elements.popLast()
        }
    }

Generic Protocol Example:

     protocol Animal {
      associatedtype Food
      var legs: Int { get }
      var sound: String { get }
      func eat(_ food: Food)
     }
     enum BirdFood {
        case seeds
        case insects
     }
     struct Peacock: Animal {
         func eat(_ food: BirdFood) {
            print("I am eating food \(food)")
         }
         typealias Food = BirdFood
         var legs: Int
         var sound: String
      }

## What is **some** keyword in Swift?
The some keyword is used to declare opaque types. The main use-case of using some keyword is when we want to hide the actual concrete return type of a method from the caller, mainly useful when writing a module/library and just method signature is exposed and implementation details are hidden. In the method signature, we can hide the actual return type as well using the opaque type.
More details here - https://docs.swift.org/swift-book/documentation/the-swift-programming-language/opaquetypes#Boxed-Protocol-Types

## What is a closure? What are the types of closures and how do you use each?

A closure is a block of code like functions which can be passed around and used in our code. Global and nested functions are a special kind of closures. Closures can take the following forms:

1. Global functions - are closures that have a name and don’t capture any values.
2. Nested functions - are closures that have a name and can capture values from their enclosing function.
3. Closure Expressions - unnamed closures written in a lightweight syntax that can capture values from their surrounding context.

Functions and closures are of reference type

## What are escaping closures and autoclosures?

1. Escaping closures are the closures passed to an argument of a function when that argument is marked with keyword @escaping. Escaping closures mean that the closure can get executed even after the function returns. This scenario is particularly useful in network calls where completionHandlers can get executed when the response comes.

<img width="679" height="202" alt="Screenshot 2025-12-09 at 11 22 09 AM" src="https://github.com/user-attachments/assets/80e4902f-76ce-436d-9a50-64a4021a3f37" />


2. Autoclosures are the closures passed to an argument of a function when that argument is marked with keyword @autoclosure. Autoclosures mean that when we pass the closure argument in the function, then we can omit the curly braces. For example: 

<img width="821" height="122" alt="Screenshot 2025-12-09 at 11 26 32 AM" src="https://github.com/user-attachments/assets/cbb9cf3e-b7fb-4210-b0de-5faaa7c0034a" />



## What is the difference between weak, strong and unowned? What is weak and unowned self?
When we use the keyword strong before a variable, it mean it will increase the memory count of that variable and hold a strong reference to it. 
Weak variable does not increase the memory count and is marked as optional
Unowned variable is also like weak in the sense that it does not increase the memory count but it is not marked as optional. Means variables marked unowned will always hold a value. 

weak and unowned self are used to break strong reference cycle between a class and a closure. We can provide weak or unowned self in the capture list of closure, to avoid cycle.
    
## What are implicitly unwrapped optionals? Tell me a use-case of it.
Implicitly unwrapped optionals are optionals which are marked with **!** rather than **?**. They can be accessed directly without using **?** operator when being used.
One special use case is when two classes have inter dependency on each other's properties such that both properties can't be nil once initialisation is complete. In this scenario, it’s useful to combine an unowned property on one class with an implicitly unwrapped optional property on the other class.

 
<img width="706" height="442" alt="Screenshot 2025-12-09 at 6 38 14 PM" src="https://github.com/user-attachments/assets/8c5f1682-d20a-4893-abd6-19db47933022" />

To set up the interdependency between the two classes, the initializer for City takes a Country instance, and stores this instance in its country property.
The initializer for City is called from within the initializer for Country. However, the initializer for Country can’t pass self to the City initializer until a new Country instance is fully initialized.

To cope with this requirement, you declare the capitalCity property of Country as an implicitly unwrapped optional property, indicated by the exclamation point at the end of its type annotation (City!). This means that the capitalCity property has a default value of nil, like any other optional, but can be accessed without the need to unwrap its value.

# Why is Swift called a type-safe language?
In Swift, if lets say part of our code requires _string_ then we can pass _int_ value to it. This is known as type-safety.

# What is optional binding?
<img width="531" height="102" alt="Screenshot 2026-03-17 at 1 16 40 PM" src="https://github.com/user-attachments/assets/b217221d-531b-4b48-9ea3-1fbc6c1478e6" />

# What is difference between assertion and precondition?
Assertion statements are always checked in debug build whereas preconditions are checked in debug as well as release builds. It means we can write as many assertions in our debug build as possible, it won't affect the production.

# What is a run loop? In what situations the run loop be used? Why does scrolling in a UIScrollView affect the time?
//TODO:
# Explain the iOS response chain and what happens during the process? What development scenarios can use the responder chain? Present the specific requirement for necessary for implementation. Eg expanding the button's click area, how to handle click events in irregularly shaped views? What are UITouch and UIGestureRecognizer? What is the relationship between two?

# What is a dispatch barrier? What is its use case?
# NSCache use for implementing image cache.