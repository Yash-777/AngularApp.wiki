Conceptes Covered

 * [Angular CLI Features For Faster Development]()
 * [TSLint, Angular-CLI Serve with Lint Watch](https://github.com/Yash-777/AngularApp/wiki/Angular-Concepts#tslint-github-npm)
 * [Lifecycle of a Component «lifecycle hooks](https://github.com/Yash-777/AngularApp/wiki/Angular-Concepts#lifecycle-of-a-component-lifecycle-hooks)
 * [Data Binding](https://github.com/Yash-777/AngularApp/wiki/Angular-Concepts#data-binding)


---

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

`.angular-cli.json`
```json
{
 "lint": [
    {
      "project": "src/tsconfig.app.json",
      "exclude": "**/node_modules/**"
    },
    {
      "project": "src/tsconfig.spec.json",
      "exclude": "**/node_modules/**"
    },
    {
      "project": "e2e/tsconfig.e2e.json",
      "exclude": "**/node_modules/**"
    }
  ]
}
```
`package.json`
```json
{
  "name": "angular-app",
  "version": "0.0.0",
  "license": "MIT",
  "scripts": {
    "ng": "ng",
    "start": "ng serve",
    "build": "ng build",
    "test": "ng test",
    "lint": "ng lint",
    "e2e": "ng e2e"
  }
}
```

---

#### Lifecycle of a Component [lifecycle hooks]

_In Angular, every component has a life-cycle, a number of different stages it goes through. There are 8 different stages in the component lifecycle. Every stage is called as lifecycle hook event. So, we can use these hook events in different phases of our application to obtain control of the components_.

Lifecylce Hooks <sup>[dzone.com](https://dzone.com/articles/angular-6-part-3-life-cycle-of-a-component)</sup>
<br />
![](https://dzone.com/storage/temp/9807927-component-lifecycle.jpg)

---

#### Data Binding

> 1) One-Way Data Binding

`Input-Values` passing from the HTML itself.
```html
<div *ngFor="let item of ['google','stack','overflow']">
  <span>HTML DATA - {{item}}</span>
</div>
```

```
<!-- @Input() num : number = 0; -->
```
`@Input, @Output` binding from the component
```html
<!--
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

> 2) Two-Way Data Binding

There are three types of data bindings in Angular 2: <sup>[dzone.com](https://dzone.com/articles/simplifying-custom-two-way-data-binding-in-angular), [blog.thoughtram.io](https://blog.thoughtram.io/angular/2016/10/13/two-way-data-binding-in-angular-2.html)</sup>

 * Interpolation
 * Event binding `e.g. (fooChange)` 
 * Property binding `e.g. [foo]`

```html
<input [value]="name" (input)="name=$event.target.value" /><br/><p>Hello {{name}}!</p>
<button               (click)="eventFunction()">{{showBindingEleValue}}</button>
<!-- HTMLElement Property Event -->
<input [(ngModel)]="username"><br/><p>Hello {{username}}!</p>
```
In fact, it turns out that two-way data binding really just boils down to event binding and property binding.

Let's understand a few important things here:

 * [value]=“name” is the property binding. We are binding the value property of the input element with the variable (or expression) name.
 * (input)=“expression” is the event binding. Whenever the input event is fired, the expression will be executed.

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


