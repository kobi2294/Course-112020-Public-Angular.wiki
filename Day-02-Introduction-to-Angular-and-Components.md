## Day 2 - Introduction to Angular & Components
### Projects:
|     |     |
| --- | --- |
| [fun-with-npm](https://github.com/kobi2294/Course-112020-Public-Angular/tree/main/Day%2002/fun-with-npm) | Demonstrating how to use npm and node js |
| [hello-angular](https://github.com/kobi2294/Course-112020-Public-Angular/tree/main/Day%2002/hello-angular) | An angular app demonstrating basic MVVM |
| [notepad](https://github.com/kobi2294/Course-112020-Public-Angular/tree/main/Day%2002/notepad) | Advanced basic app showing CSS3 and more angular directives | 
| [ex1-solution](https://github.com/kobi2294/Course-112020-Public-Angular/tree/main/Day%2002/ex1-solution) | Solution to the first exercise practicing basic angular capabilities |

### How to use Node, Npm, and Tsc
* We have installed NodeJS from the website and run javascript files using node
* Npm was also installed and we used it to install the typescript compiler globally
* We have created ts project and compiled it with TSC and run it with Node

### Introduction to angular
* We used npm to intall the angular CLI
* We used the cli to generate a new angular project using `ng new`
* we have run the application using `ng serve` and viewed the application in the browser
* We went over the project structure and files, including `main.ts`, `index.html` and `styles.css`
* We have inspected the App Module and App Component and understood that
    * Angular applications are divided into Modules
    * A plain class turns into an Angular module using the `@NgModule` Decorator
    * Angular Modules contain components (amongst other things)
    * A plain class turns into an Angular Component using the `@Component` Decorator
* The anuglar engine inspects the DOM, and applies it's magic on elements it recognizes as components
    * Inject the template into the DOM node
    * Instantiate the component class
    * Bind the html to the component instance members
    
### Introduction to angular binding
* We created the angular search
* We have seen how to "think MVVM" - describing the logic of our application in the view model and then writing the view and binding it to the view model.
* We have created a search application view model the performs search of a keyword
* We have seen `*ngIf` and `*ngFor` and understood what are structural directives and how they work
* We have used the `[disabled]` directive to disable the search box and button when the search is in progress

### Introduction to Grid Layout
* We have seen the Grid layout, and how to use it to create modren responsive UI layout
* We have seen how to declare grid lines using `grid-template-rows` and `grid-template-columns` on the container
* We have seen how to place grid children on a specific row or columns using `grid-row` and `grid-column` properties
* for more information, see the [complete guide to grid on CSS TRICKS](https://css-tricks.com/snippets/css/complete-guide-grid/): 
* Learn Grid by playing a game: [Grid Garden](https://cssgridgarden.com/)

### The notepad app
* We have created a responsive layout using css grid
* We have created a view model holding the lists of colors, fonts and sizes and the selected item in each array
* We have added actions that modify the selected color, font and size
* We have created a list of items in the HTML, and allowed to select color, size and font
* We have used fancy CSS to decorate it and make the app look nice
* We have learned about [class.XXX] and [style.XXX] directives

### Exercise 1: Question App
* The first exercise, described [here](https://github.com/kobi2294/Course-112020-Public-Angular/wiki/Exercises)

### Componantization of the notepad component
* We agreed that writing full scale applications in one component is difficult to maintain, which is why angular was built to support multi-component applications
* We created a `title` component that presents a title
* We have used the `@Input` Decorator to add input properties that may be passed through the HTML





