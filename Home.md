Samples: https://stackblitz.com/edit/angular-simple-login

Variable Declaration and Initialize.
```
Javascript
	var name = "Yash";

TypeScript
	var name:string = "Yash"; 
	var score1:number = 50;
	// Declare a tuple type    // Initialize it
	let x: [string, number];   x = ["hello", 10]; // OK
	let notSure: any = 4;

Angualr:
	const version: string="22.2.2";
```
	
To see your app in the browser so far, enter the following command in the terminal window:
```
ng serve | npm start // Serve the application
```

> Component - is a directive with view
>
> Directive - is a decorator with out View `<h1> Angular {{title | uppercase}} </h1>`

[Architecture overview](https://angular.io/guide/architecture)
![](https://angular.io/generated/images/guide/architecture/overview2.png)

[Directives](https://github.com/Yash-777/AngularSpringProject/wiki/Angular-Errors)
```
components
	@Component({
	  selector: 'app-root', // This content render in <app-root> element of src/index.html
	  templateUrl: './app.component.html',
	  styleUrls: ['./app.component.css']
	})
	export class AppComponent {
	  title = 'Lazy loading feature modules';
	}
components communicatons shared data
  @ViewChild
  @input
  @output
	------------------------------------------------------------------------	
	@ViewChild("component1") childComp: Component1;
	@ViewChild("scrolledTill") childCompUsedinHTML: ScrollPositionComponent;
	
	<app-scroll-position #childCompUsedinHTML></app-scroll-position>
	------------------------------------------------------------------------
	// Input for the component form where it get the data from this class.
	// Angular automatically updates data-bound properties during change detection.
	@Input() student: MyStudents; // https://angular.io/api/core/Input
	
```

Modules
 * Feature Modules are created with out any routing, from the `*.module.ts` export the components. So, that it can accessed in other Modules if it import that `*.module`.
 * Lazy Loading Feature Modules are created with routing, these are routed as loadChildren as modeule. it’s not included in the global scope of your app Module, loaded only on demand by default. 
```
const routes: Routes = [
	{ path: 'user', component: UsersComponent }, // Feature
	{ path: 'customers', loadChildren: 'app/customers/customers.module#CustomersModule' } // Lazy Loading Feature
]
@NgModule({
	imports: [
		RouterModule.forRoot(routes), // RouterModule
		UsersModule                   // Feature Module
		// Lazy Loading Feature Modules no need of any entery here.
	],
	declarations: [ AppComponent ],
	providers: [ AuthGuardService ],
	bootstrap: [ AppComponent ]
})
```
> If we need thard party libraries then we need to download them form NPM- Node Package Modules, <br />
> add them in `.angular-cli.json` « `"scripts": [ "../node_modules/jquery/dist/jquery.js" ]`

`index.html`, `AppComponent`, `app.component.html`.
```
<body>
  <app-root>Loading...</app-root>
</body>

@Component({
  selector: 'app-root', // This content render in <app-root> element of src/index.html
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  title = 'Lazy loading feature modules';
}

<nav>
	<a routerLink="user">UsersComponent</a>
</nav>
<div>
	<router-outlet></router-outlet> // Components view get display here.
</div>
```

----

Clone Remote Rrpository to loacl machine.
```cmd
D:\AngularProjects>git clone https://github.com/Yash-777/AngularApp.git
Cloning into 'AngularApp'...
warning: You appear to have cloned an empty repository.
```

```
aot compiler
    js libraries for differnet browser varies, So to we need to write accordingly. So to avoid we go for TS.
      TypeSafety - Ts while developing Compliletime we can find the function params types, in js we need to check at runtime
lazyloading

NgModule
	@NgModule({
	  imports:      [ BrowserModule, AppRoutingModule ], // NgModule
	  providers:    [ Logger ],        // Services to access in all parts of the app
	  declarations: [ AppComponent ],  // The components, directives, and pipes that belong to this NgModule.
	  // exports:      [ AppRoutingModule ],
	  bootstrap:    [ AppComponent ]   // bootstrapped entry component
	  // The main application view, called the root component, which hosts all other app views.
	})
	export class AppModule { }
Routes
> Feature Modules are created with out any routing, from the *.module.ts export the components.
 So, that it can accessed in other Modules if it import that *.module.
> Lazy Loading Feature Modules are created with routing, these are routed as loadChildren as modeule.
app/LazyFeatur_Modules/moduleName.module#ModuleClassName
	const routes: Routes = [
	  {
		path: 'users',
		children: [
		  { path: '', component: UsersComponent },
		  { path: ':id', component: UserComponent, outlet: 'user-id' }
		]
	  },
	  { path: 'customers', loadChildren: 'app/customers/customers.module#CustomersModule' },
	  { path: '', redirectTo: '', pathMatch: 'full' }
	];
```

```
form data
   template-driven
   reactive
   

Angular Glossary
AOT
Class decorator 
	@Component
	@Directive
	@Pipe
	@Injectable
	@NgModule
Data binding allow apps to display data values to a user and respond to user actions (such as clicks, touches, and keystrokes).	
	Interpolation. {{ args }} «  <img src="{{heroImageUrl}}" style="height:30px">
	Property binding.  [property] « <img [src]="heroImageUrl">
	Event binding. (event) « <button (click)="onSave()">Save</button>
	Attribute binding.
	Class binding.
	Style binding.
	Two-way data binding with ngModel. <input [(ngModel)]="currentHero.name">

promises, obserables

==============

Promise Funcitons 
	new Promise((resolve, reject) => {

	}).resolve('Success').then(function(value) {
	  console.log(value); // "Success"
	}, function(value) {
	  // not called
	});

Callable Functions « Function inside a funciton
Variable Functions

```

#### Getting Started with [GitHub Desktop](https://help.github.com/desktop/guides/getting-started-with-github-desktop/) <img src="https://desktop.github.com/images/desktop-icon.svg" alt="GitHub Desktop" width="40" height="40">

Extend your GitHub workflow beyond your browser with [GitHub Desktop](https://desktop.github.com/), completely redesigned with Electron. Get a unified cross-platform experience that’s completely open source and ready to customize.

----

```ng
D:\AngularProjects\AngularApp>ng version
    _                      _                 ____ _     ___
   / \   _ __   __ _ _   _| | __ _ _ __     / ___| |   |_ _|
  / △ \ | '_ \ / _` | | | | |/ _` | '__|   | |   | |    | |
 / ___ \| | | | (_| | |_| | | (_| | |      | |___| |___ | |
/_/   \_\_| |_|\__, |\__,_|_|\__,_|_|       \____|_____|___|
               |___/
@angular/cli: 1.2.6
node: 6.10.2
os: win32 x64
@angular/animations: 4.4.7
@angular/common: 4.4.7
@angular/compiler: 4.4.7
@angular/core: 4.4.7
@angular/forms: 4.4.7
@angular/http: 4.4.7
@angular/platform-browser: 4.4.7
@angular/platform-browser-dynamic: 4.4.7
@angular/router: 4.4.7
@angular/cli: 1.2.6
@angular/compiler-cli: 4.4.7
@angular/language-service: 4.4.7
```