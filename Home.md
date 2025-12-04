# Resources
1. https://docs.swift.org/swift-book/documentation/the-swift-programming-language - Theory
2. https://developer.apple.com/tutorials/develop-in-swift/welcome-to-develop-in-swift-tutorials - Practice along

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

