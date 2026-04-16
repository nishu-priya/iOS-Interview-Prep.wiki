# What factors to keep in mind to create an application which can scale - from app developer perspective?
**1. Modular and Composable Architecture**

Scaling a codebase is often harder than scaling a server. If your app is a monolith, adding features or developers will eventually lead to "merge hell" and regression bugs.

Feature Modularization: Break the app into independent, testable modules (e.g., Auth, Payments, Search). This allows teams to work in parallel and enables dynamic delivery (loading features only when needed).

Dependency Injection (DI): Use DI to keep modules decoupled. This makes it easier to swap implementations (like changing a local database for a remote one) as the app grows.

Advanced Patterns: Move beyond basic MVC. Patterns like VIPER or Clean Architecture provide clear boundaries between business logic and UI, which is essential for long-term maintenance

**2. Smart Data Management & Networking**

As your user base grows, inefficient network calls and heavy data payloads will kill your app's performance and increase infrastructure costs.

BFF (Backend for Frontend): Instead of the mobile app calling 10 different microservices, use a BFF layer to aggregate data into a single, optimized response. This reduces latency and saves battery life.

GraphQL over REST: Use GraphQL to let the app request exactly what it needs, preventing over-fetching—a major bottleneck when scaling.

Edge Caching: Utilize Content Delivery Networks (CDNs) and edge computing to serve static assets and even dynamic API responses closer to the user.

**3. Offloading & Concurrency**

A scalable app must remain responsive regardless of the workload.

Swift Concurrency / Kotlin Coroutines: Use modern language features (like async/await and Actors in Swift) to handle heavy tasks without blocking the main thread.

Background Processing: Move non-essential tasks (analytics, image processing, log syncing) to background tasks to keep the UI at a fluid 60/120 FPS.

**4. Resilience and Observability**

You cannot scale what you cannot measure. When you go from 1,000 to 1,000,000 users, "edge case" bugs become daily occurrences.

Feature Flags: Use tools like LaunchDarkly or Firebase Remote Config to roll out features to 5% of users first. This allows you to "kill" a buggy feature without a new App Store release.

Graceful Degradation: If a non-essential service (like "Recommended Products") fails, the app should still function. Design your UI to handle empty states or cached data elegantly.

Real-Time Monitoring: Implement distributed tracing and specialized mobile performance monitoring (e.g., Sentry, New Relic) to catch memory leaks and slow frames in production.



# Explain SOLID principles.

https://www.kodeco.com/21503974-solid-principles-for-ios-apps 

S - Single Responsibility Principle

O - Open Closed Principle

L - Liscov Substitution Principle

I - Interface Segregation Principle

D - Dependency Inversion Principle


*Single-Responsibility* A class should have one, and only one, reason to change.
Each class or type you define should have only one job to do. That doesn’t mean you can only implement one method, but each class needs to have a focused, specialized role.

*Open-Closed*
Software entities, including classes, modules and functions, should be open for extension but closed for modification.
This means you should be able to expand the capabilities of your types without having to alter them drastically to add what you need.

*Liskov-Substitution*
Objects in a program should be replaceable with instances of their subtypes without altering the correctness of that program.
In other words, if you replace one object with another that’s a subclass and this replacement could break the affected part, then you’re not following this principle.

*Interface-Segregation*
Clients should not be forced to depend upon interfaces they do not use.
When designing a protocol you’ll use in different places in your code, it’s best to break that protocol into multiple smaller pieces where each piece has a specific role. That way, clients depend only on the part of the protocol they need.

*Dependency-Inversion*
Depend upon abstractions, not concretions.
Different parts of your code should not depend on concrete classes. They don’t need that knowledge. This encourages the use of protocols instead of using concrete classes to connect parts of your app. 

# Architecture Diagram for VIPER

<img width="1446" height="452" alt="viperArchitecture" src="https://github.com/user-attachments/assets/40840a8d-3f0f-401b-a0df-14a2dded21fb" />

# Describe app-security measures
Need to add more points here
Link 1 - https://www.freecodecamp.org/news/how-to-build-secure-ios-apps-in-swift-common-security-pitfalls-and-how-to-fix-them/

In case the above link is not working, use the drive link - https://drive.google.com/file/d/13NxSjurzGj1azMDJ3_DtvDnnl9_YzkSi/view?usp=drive_link

The best security practices in brief are:

* Storing sensitive information in keychain and NOT in UserDefaults or Disk.

* Use of HTTPS instead of HTTP for securing data in transit.

* Use certificate/ssl pinning to prevent man in the middle attack. In this method, client stores a valid server cetrificate or public key hash of that certificate with it. Then when client tries to establish connection with server, the server challenges the client to prove its authenticity. Then client compares the server certificate key hash with its locally stored key hash. If both matches, then client sends the server a valid credential. This is how pinning works. If an attacker tries to infiltrate using a different cert, then the hash won't match and the connection would not be established.

* Relying on server for authentication and authorization rather than client. Using JWT for session management and using refresh tokens to protect against token theft.

* Obfuscating client code with tools like SwiftShield.

* Secure logging practices, like don't log sensitive information. 

* Regular security scans in the codebase using tools like MobSF(Mobile Security Framework).

* Input data validation at client side as well instead of trusting server completely.
# What are common design patters? Explain Adapter, Strategy, Observer, Factory, Bridge, Singleton
# Explain the difference between architectures MVC, MVVM, VIPER, MVP
