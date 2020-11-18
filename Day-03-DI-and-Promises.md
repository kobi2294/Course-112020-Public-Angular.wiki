## Day 03 - Components Output, Dependency Injection and Promises
### Projects:
|     |     |
| --- | --- |
| [notepad](https://github.com/kobi2294/Course-112020-Public-Angular/tree/main/Day%2003/notepad) | Advanced Components with Inputs and Outputs |
| [fun-with-di](https://github.com/kobi2294/Course-112020-Public-Angular/tree/main/Day%2003/fun-with-di) | Deep dive into Dependency Injection in angular |
| [fun-with-promises](https://github.com/kobi2294/Course-112020-Public-Angular/tree/main/Day%2003/fun-with-promises) | Introduction to promises in JS |

### Components - continued
* We saw how to feed `@Input` properties with "live" data through Binding and understood the flow of data through the `Input` properties
* We used the `@Output` Directive and the `EventMitter<T>` class to create our own events and raise them in our components
* We used the `(event)="action()"` Syntax to respond to an event in the container component
* We used the `$event` keyword to access event data

### Introduction to Dependency Injection 
* We talked about the motivation to use a dependency injection infrastructure
* We saw how to create a service - an object encapsulating a bit of logic and perhaps data
* We defined the terms:
    * **Consumer** - the object that requires dependency
    * **Injection request / token** - The item that the consumer asks for, to be provided using dependency in the constructor
    * **Injector** - An object responsible for resolving (providing, injecting) the injection request
    * **Provider** - The algorithm, or logic, used to resolve the injected object
* We saw how to define injecter and provider using the `providers` property of a Module, or Component
* We understood the effect of defining a component as injector, and how to use the component hierarchy as injector hierarchy
* We saw how to define a provider that used another class instead of the requested class
* Finally, we saw how to define a service as Injectable so it can also consume dependencies

### Introduction to Promises and Async Development
* We defined a promise as an object that tells us if an action that takes time has completed, and what is the result
* We saw that we can not "pull" that information, but rather have to use the `.then` and `.catch` methods and provide callbacks that will be called when the promise completes
* We saw how to create a promise using the `Promise Constructor`.
* We understood what `async` and `await` keywords do and how do they affect the compilation
* We understood that the `.then` method, and the `async` keywords, also create promises, out of other promises
* We saw how to use `Promise.resolve` to create a promise that is already completed when it is created
* We saw how to use `Promise.all` and `Promise.race` to group promises together and wrap them in a single promise that returns all the results from all the promises or from the first one to complete.
* We understood how to create proper services, that return promises from all public methods
