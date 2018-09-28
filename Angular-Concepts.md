Conceptes Covered

 * [Ahead-of-time (AOT) compilation](https://github.com/Yash-777/AngularApp/wiki/Angular-Concepts#ahead-of-time-aot-compilation)
 * [Angular CLI Features For Faster Development](https://github.com/Yash-777/AngularApp/wiki/Angular-Concepts#angular-cli-features-for-faster-development)
 * [TSLint, Angular-CLI Serve with Lint Watch](https://github.com/Yash-777/AngularApp/wiki/Angular-Concepts#tslint-github-npm)
 * [Lifecycle of a Component «lifecycle hooks](https://github.com/Yash-777/AngularApp/wiki/Angular-Concepts#lifecycle-of-a-component-lifecycle-hooks)
 * [Data Binding](https://github.com/Yash-777/AngularApp/wiki/Angular-Concepts#data-binding)


---

#### Angular Framework <sup>[greycampus.com](https://www.greycampus.com/blog/programming/top-30-interview-questions-and-answers-on-angular-5)</sup>

Angular is not a programming language like Javascript or Typescript. Angular is a front-end or client-side (`user's browser`) Framework, which needs a programming language like Typescript (developed by Microsoft).

Angular is a product developed and maintained by the techie giant Google and has adopted the SPA (Single Page Application) principles.

For every new version Typescript version get changed.

| Angular | Typescript | RxJS |
| :-- | :-- | :-- |
| 2 | 2.1 | |
| 4 | 2.3 | 5.4 |
| 5 | 2.4 | 5.5 |

 * A build tool to make the js bundles (files) lighter
 * Ahead of Time (AOT) is updated to be on by default

> Angular 4

 * Animation module is saperated from core module.
 
> Angular 5

 * Events like ActivationStart and ActivationEnd are introduced in Router
 
#### Building blocks of Angular

The Angular application is made using the following:
<br />
Modules,Component,Template,Directives,Data Binding,Services,Dependency Injection,Routing

----

#### Ahead-of-time (AOT) compilation

The Angular ahead-of-time (AOT) compiler converts your Angular HTML and TypeScript code into efficient JavaScript code during the build phase before the browser downloads and runs that code. This is the best compilation mode for production environments, with decreased load time and increased performance. 
By compiling your application using the ngc command-line tool, you can bootstrap directly to a module factory, meaning you don't need to include the Angular compiler in your JavaScript bundle.

#### `index.html`

The index.html file is the starting point of the application. The body portion of this file loads the bootstrap script and creates the my-app component. This component in turn loads other components into the application.

#### Angular [CLI Features For Faster Development](https://medium.com/@IMM9O/angular-cli-features-not-used-too-much-e9d41e18a4dc)

_Angular Cli it’s powerful tool you can maximize your productivity if you use it right, staring from generating new app to build process all this steps is done without writing any line of code and that’s make us focus on business of our app, but there is more than that, let’s dive in_

**`.angular-cli.json`** « [`./node_modules/@angular/cli/lib/config/schema.json`](https://github.com/angular/angular-cli/blob/master/packages/angular/cli/lib/config/schema.json)

 * Angular with [JQuery Library](https://github.com/Yash-777/AngularApp/wiki/Angular-with-JQuery-Library)
   > Global `scripts, styles`  to be included in the build.
   >
   > `"scripts": [ "../node_modules/jquery/dist/jquery.js" ]`

 * Target where to provide Your services:
  
   _angular cli by default doesn't provide your service in any module especially if your app contains multi-modules, so how we can provide our service during creation without add it manually, so simple see example blow_

         // this command will provide  a service in RootModule
         ng g s [Service Name] --module=Root

    ![](https://cdn-images-1.medium.com/max/1600/1*M62L8oNJ_mNaF1k0m_cxZg.jpeg)

#### TSLint <sup>[GitHub](https://github.com/palantir/tslint), [npm](https://www.npmjs.com/package/tslint)</sup>

> An extensible static analysis linter for the TypeScript language

TSLint is an extensible static analysis tool that checks TypeScript code for readability, maintainability, and functionality errors. 

#### Angular-CLI Serve with Lint Watch

> Make your code really shine. Run your unit-tests or your end-to-end tests with the breeze of a command. Execute the official Angular linter and run clang format.

```json
{ /* `.angular-cli.json` */
 "lint": [
    {
      "project": "src/tsconfig.app.json | tsconfig.spec.json | tsconfig.e2e.json",
      "exclude": "**/node_modules/**"
    }
  ]
}
{ /* `package.json` */
  "name": "angular-app",
  "version": "0.0.0",
  "license": "MIT",
  "scripts": { "ng": "ng", "start": "ng serve", "build": "ng build", "test": "ng test",
               "lint": "ng lint",  "e2e": "ng e2e" }
}
```

---

#### Lifecycle of a Component [lifecycle hooks]

_In Angular, every component has a life-cycle, a number of different stages it goes through. There are 8 different stages in the component lifecycle. Every stage is called as lifecycle hook event. So, we can use these hook events in different phases of our application to obtain control of the components_.

Lifecylce Hooks <sup>[dzone.com](https://dzone.com/articles/angular-6-part-3-life-cycle-of-a-component)</sup>
<br />
![](https://dzone.com/storage/temp/9807927-component-lifecycle.jpg)

 * **ngOnChanges** – This event executes every time when a value of an input control within the component has been changed. It always receives a change data map, containing the current and previous value of the bound property wrapped in a SimpleChange.
 * **ngOnInit** – This event initializes after Angular first displays the data-bound properties or when the component has been initialized.
 * **ngDoCheck** – This event is triggered every time the input properties of a component are checked. this method allows us to implement our own custom change detection logic or algorithm for any component.

 * **ngOnDestroy** - This method is called just before the component is removed from the DOM.

---

#### Data flow
```html
<!-- `Input-Values` passing from the HTML itself. -->
<div *ngFor="let item of ['google','stack','overflow']">
  <span>HTML DATA - {{item}}</span>
</div>

<!-- @Input, @Output binding from the component
@Input() num : number = 0;
increment():void {
    this.num++;
}

@Output() arrayData : String[] = [ "1", "2", "3", "..." ];
-->
<div>
<button (click)="decrement()" >Increment</button>
  <b>Count: {{num}}</b>
</div>
<div *ngFor="let item of arrayData">
  <span>Component Data - {{item}}</span>
</div>
```

#### Data Binding

 > * **View  :** HTML Element's `Property`|`Attribute` as **Target**
 > * **Source:** Angular Component's `Property`|`Variable` as data **Source**

 1) One-Way Data Binding `data flow: from the source-to-view, from view-to-source`
 2) [Two-Way Data Binding](https://angular.io/guide/template-syntax#ngModel) `data flow: from view-to-source-to-view` « `[( )] = BANANA IN A BOX`

There are three types of data bindings in Angular 2: <sup>[dzone.com](https://dzone.com/articles/simplifying-custom-two-way-data-binding-in-angular), [blog.thoughtram.io](https://blog.thoughtram.io/angular/2016/10/13/two-way-data-binding-in-angular-2.html)</sup>

 * Interpolation ( [`{{expression}}`](https://angular.io/guide/template-syntax) )
 * Event binding ( [`(event)`](https://angular.io/guide/template-syntax) ) 
 * Property binding ( [`[property]`](https://angular.io/guide/template-syntax) ) « Write a template property binding to set a property of a view element. 

> Attribute, class, and style bindings

A class binding is a good way to add or remove a single class.

```html
<button [style.color]="isSpecial ? 'red': 'green'">Red</button> <!-- [style.style-property] -->
<label  [style.font-size.px]="size">FontSize: {{size}}px</label>
<button [style.font-size.%]="!isSpecial ? 150 : 50" >Small[%], Big[em]</button>
```

_While this is a fine way to toggle a single class/style name, the NgClass/NgStyle directive is usually preferred when managing multiple `class names`/`inline styles` at the same time._

> Built-in attribute directives:

Attribute directives listen to and modify the behavior of other HTML elements, attributes, properties, and components. They are usually applied to elements as if they were HTML attributes, hence the name.

 * [`NgClass`](https://angular.io/api/common/NgClass) - add and remove a set of CSS classes `class NgClass implements DoCheck`
 * [`NgStyle`](https://angular.io/api/common/NgStyle) - add and remove a set of HTML styles `class NgStyle implements DoCheck`
 * [`NgModel`](https://angular.io/api/forms/NgModel) - two-way data binding to an HTML form element `class NgModel extends NgControl implements OnChanges, OnDestroy`

```html
<some-element [ngClass]="stringExp|arrayExp|objExp">...</some-element>
<button [ngClass]="isEnabled ? 'button' : 'button disabled'">Login</button> <!-- [?: condition single class] -->
<!-- CSS « .special { color: #1976d2; }, Comp « isSpecial: boolean = true; -->
<label [class.special]="isSpecial" [ngStyle]="{ 'font-size.px': 20 }">Username</label>

<some-element [ngStyle]="objExp">...</some-element>
<label [ngStyle]="{ 'font-size'   : '22px' }" for="password">Password</label>

<button (click)="onSave()">Save</button>
```

In fact, it turns out that two-way data binding really just boils down to event binding and property binding.

 1) `<input>` element's value property and input event.
 2) That ngModel directive hides these onerous details behind its own ngModel input and ngModelChange output properties.
 3) You can do better [(ngModel)] syntax. You shouldn't have to mention the data property twice. Angular should be able to capture the component's data property and set it with a single declaration.

```html
<!-- HTMLElement Property Event -->
<input [value]="name" (input)="name=$event.target.value" /><br/><p>Hello {{name}}!</p>
<button               (click)="eventFunction()">{{showBindingEleValue}}</button>

<!-- 1 -->
<input [value]="currentHero.name"
       (input)="currentHero.name=$event.target.value" >
<!-- 2 -->
<input
  [ngModel]="currentHero.name"
  (ngModelChange)="currentHero.name=$event">
<!-- 3 -->
<input [(ngModel)]="currentHero.name">
```

**`InputEventObject`** « The DOM input event is fired synchronously when the value of an `<input>, <select>, or <textarea>` element is changed. Interface `Event`, [`InputEvent`](https://developer.mozilla.org/en-US/docs/Web/API/InputEvent)

_The [Event interface](https://developer.mozilla.org/en-US/docs/Web/API/Event) represents any event which takes place in the DOM; some are user-generated (such as mouse or keyboard events), while others are generated by APIs (such as events that indicate an animation has finished running, a video has been paused, and so forth). There are many types of events, some of which use other interfaces based on the main Event interface. Event itself contains the properties and methods which are common to all events._

Two-way data binding combines the input and output binding into a single notation using the ngModel directive.<sup>[angular-2-training-book.rangle.io](https://angular-2-training-book.rangle.io/handout/components/app_structure/two_way_data_binding.html)</sup>
```html
<input [(ngModel)]="name" >
<!-- What this is doing behind the scenes is equivalent to -->
<input [ngModel]="name" (ngModelChange)="name=$event">
```
To use ngModel directive, we need to import FormsModule in the application:
```ts
import { NgModule }      from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { FormsModule }   from '@angular/forms';
import { AppComponent }  from './app.component';
@NgModule({
    imports:      [ BrowserModule,FormsModule ],
    declarations: [ AppComponent],
    bootstrap:    [ AppComponent ]
})
export class AppModule { }
```
To create your own component that supports two-way binding, you must define an _**@Output property to match an @Input, but suffix it with the Change**_. The code example below, inside class CounterComponent shows how to make property count support two-way binding.
```ts
import { Component, Input, Output, EventEmitter } from '@angular/core';

@Component({
  selector: 'rio-counter',
  templateUrl: 'app/counter.component.html'
})
export class CounterComponent {
  @Input() count = 0;
  @Output() countChange = EventEmitter<number>();

  increment() {
    this.count++;
    this.countChange.emit(this.count);
  }
}
```

---
 * Error: can't have multiple template bindings on one element <sup>[ngx-init](https://www.npmjs.com/package/ngx-init)</sup>


