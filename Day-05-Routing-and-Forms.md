## Day 05 - Routing and Forms

### Projects:
|     |     |
| --- | --- |
| [fun-with-routing](https://github.com/kobi2294/Course-112020-Public-Angular/tree/main/Day%2005/fun-with-router) | Demonstrates how to manually set up a router and creates client-side links  |
| [movies-app](https://github.com/kobi2294/Course-112020-Public-Angular/tree/main/Day%2005/movies-app) | A router based data browsing application showing parameters, guards, and other router features |
| [fun-with-forms](https://github.com/kobi2294/Course-112020-Public-Angular/tree/main/Day%2005/fun-with-forms) | Using Reactive Forms to control user input |

### Introduction to routing
* How to use the router by importing the router module
* How to configure the router using `RouterModule.forRoot`
* We created a navigation bar using the `RouterLink` directive instead of `href`
* We saw how to mark the current page in the nav bar by using the `RouterLinkActive` directive and some CSS
* We saw how to divide our app into modules, specifically how to create a routing module to encapsulate navigation logic

### Advanced routing
* We saw how to pass parameters to a routed component
* We saw how to use RxJS to create a component that responds to parameters change
* We saw how to create a guard that communicates with the authentication service to prevent entering a page without login in first
* We saw how to make the guard and authentication service, play together to allow redirecting to the desired page after login

### Introduction to Reactive Forms
* We have seen how to start using angular reactive forms by incorporating `ReactiveFormsModule` 
* We have constructed instances of `FormControl` to manage specific fields
* We have connected the input elements to the managing `FormControl` using the `[FormControl]` directive
* We have grouped the form controls into a single `FormGroup` and used its method and properties to collectively manage all the form controls together
* We have used the css classes `ng-valid`, `ng-invalid`, `ng-touched`, `ng-dirty` to highlight invalid fields. 
* We have used the `valid` and `invalid` properties of the form group to control the ability to submit the data
* We have used the `.value` property to get the value of a form control, or a complete object.
* We have used the `.errors` property to present error information to the user
* We have seen how to create nested objects using a nested `FormGroup`
* We saw how to create parameterized validators
