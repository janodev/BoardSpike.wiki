# Inversion of control

**Inversion of control** is a pattern that delegates dependency creation (aka **dependency injection**) to a factory (aka **dependency container**) to improve decoupling and unit-testability.

Mind the differences:
* Dependency injection is about wiring: how one object knows another.
* Dependency inversion is about the level of abstraction: code should never depend on code that is at a lower level of abstraction.
* Inversion of control is about the direction: what object initiates communication.

The term inversion of control comes from the object not being in control of its dependencies. Because dependency injection is the essence of inversion of control, both terms are usually interchangeable.

# IOC Pattern

**Situation**
* Each application is (or should be) composed of components.
* These components need configuration (eg: dependencies to other components), and provide services.
* The caller of these services shouldn’t create and configure the services it needs because that coupling would complicate implementation.

**Solution**
* Encapsulate object creation and configuration details in a factory.
* It is that factory and not the component itself, that is going to set the application flow, the dependencies between objects, and the configuration defaults.
* Example: Spring is a framework that manages creation, configuration, and lifecycle of components according to xml configuration files. The application on top of Spring declares its needs and Spring supply them.

**Resulting situation**
* High level components depend on low level components, but not viceversa. This is essential to separate responsibilities in an architecture.
* Components ignore their role in the system. This isolates them from external changes, which improves reusability, teastability, enables replacement, and simplifies implementation.

# Ways to inject dependencies

## Constructor

You pass parameters through the initializer. 

Inn Swift, you may have a designated initializer that doesn’t allow injection. For instance, if you add a custom initializer to a UIViewController, you will have to implement `init(coder:)` too. In this case, you will have to disable `init(coder:)` with a fatalError or consider property injection.

## Container

If your system reaches a level of complexity where manual DI becomes a chore, weigh that against the team learning curve of a DI container framework.

Container features:

* It registers an instance with scope shared, or new.
* It resolves an instance, optionally passing a parameter.
* It may detect cyclic dependencies.
* Injection with annotations.

Cons
* Creates coupling with the container.

Pros:
* Knowledge about type construction is kept in the container.

Examples of containers: [Resolver](https://github.com/hmlongco/Resolver), [quickbirdstudios article](https://quickbirdstudios.com/blog/swift-dependency-injection-service-locators/).

## Factory

One way: default and test factory.

![BasketFactory](https://github.com/janodev/BoardSpike/raw/master/Wiki/BasketFactory.png)

Another way: “assembler” style.

1. For a class Potato, create a factory class PotatoAssembler
2. Create two PotatoAssembler subclasses: AppAssembler and TestAssembler.
3. Extend PotatoAssembler `where Self: TestAssembler` with a resolve() method that returns a test implementation.

![SuperHeroAssembler](https://github.com/janodev/BoardSpike/raw/master/Wiki/SuperHeroAssembler.png)

## Global object

Put all the dependencies on a global object. Good for a handful of dependencies.

Pros:
* Less boilerplate because it avoids injecting multiple parameters through a constructor.
* Testing is still possible. Just change dependencies in the global object during testing.

Cons:
* Dependencies are not explicit if you reference globally.
* Complex dependencies may need a dedicated container that detects cycles.

## Properties

This is where dependencies are injected by setting properties.

```swift
class BasketViewController: UIViewController {
    var basketService: BasketService! = nil
}

let basketViewController = BasketViewController()
basketViewController.basketService = BasketService()
```

Cons
* An object may be initialized in an inconsistent state.
* You have to examine the properties to know what to set.
* Properties need to be optional or forced unwrapped.

## Protocol composition

* Each constructor has a dependencies initializer, and possibly other parameters.
* Changing dependencies requires only tweaking the typealias.
* We can extend the protocol for app or testing with a default value, and also pass an arbitrary object.

Example
```swift
import Foundation

struct PotatoRepository {}

protocol HasPotatoRepository 
{
    var PotatoRepository: PotatoRepository { get }
}

// --

protocol PotatoUseCaseProtocol {}

struct PotatoUseCase: PotatoUseCaseProtocol
{
    typealias Dependencies = HasPotatoRepository
    
    private let dependencies: Dependencies
    
    init(_ dependencies: Dependencies) 
    {
        self.dependencies = dependencies
    }
}

// --

struct PotatoUseCaseFactory 
{
    struct Dependencies: HasPotatoRepository 
    {
        let PotatoRepository = PotatoRepository()
    }
    
    static func resolve() -> PotatoUseCaseProtocol 
    {
        return PotatoUseCase(Dependencies())
    }
}
```