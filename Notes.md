#### Skip Test Files  <sup>angular-cli ~ [issuecomment](https://github.com/angular/angular-cli/issues/1256#issuecomment-479418162)</sup>

#### application
```
ng generate application <name> [options]
```
| OPTION | DESCRIPTION |
| :-- | :-- |
| --skipTests=true\|false |When true, does not create "spec.ts" test files for the app.<br />Default: false<br />Aliases: -S |

#### [component](https://angular.io/cli/generate#component)
```
ng generate component <name> [options]
```
| OPTION | DESCRIPTION |
| :-- | :-- |
| --skipTests=true\|false | When true, does not create "spec.ts" test files for the new **`component`**/`directive`/**`class`**/`guard`.<br />Default: false |
| --spec=true\|false | _**Deprecated**_: Use "skipTests" instead.<br />When true (the default), generates a "spec.ts" test file for the new component.<br />Default: true |

Angular 2:
```
ng g c component-name --spec false
```
[angular-cli.json](https://github.com/Yash-777/AngularApp/blob/master/.angular-cli.json)
```json
"defaults": {
  "spec": {
    "class": false,
    "component": true,
    "directive": true,
    "module": false,
    "pipe": true,
    "service": true
  }
}
```

---

Start server with browser opening:

[**`ng serve`**](https://github.com/angular/angular-cli/wiki/serve) builds the application and starts a web server.

> When you run the server CLI converts `.ts` to `.js` and add these `.js` file in `index.html`.

Change in [`package.json`](https://github.com/Yash-777/AngularApp/blob/master/package.json) file such that it start with given port:
```
From:
  "start": "ng serve"
To:
  // Windows
  "start":"start http://localhost:8081 & node bin/www"
  // Mac
  "start":"open http://localhost:8081 && node bin/www"
  // Linux
  "start":"xdg-open http://localhost:8081 && node bin/www"
```
Usage from [command line](https://www.npmjs.com/package/live-server#usage-from-command-line)

`--open` (`-o`) Opens the url in default browser.
```
ng serve --port 8080 --open
```

----

#### [Component Interaction](https://angular.io/guide/component-interaction) uing `@Input` and `Output` decorations.

Pass data from parent to child with input binding<br />


> Input and Output properties

An Input property is a settable property annotated with an @Input decorator. Values flow into the property when it is data bound with a property binding

An Output property is an observable property annotated with an @Output decorator. The property almost always returns an Angular EventEmitter. Values flow out of the component as events bound with an event binding.


Angular 2 Design Patterns:<sup>[slideshare](https://www.slideshare.net/fitc_slideshare/angular-2-design-patterns)</sup>

| Parent [] - [Property binding](https://angular.io/guide/template-syntax#property-binding--property-) ( [property] ) | Child () - [Event binding](https://angular.io/guide/template-syntax#event-binding-event) (event) |
| :-- | :-- |
| ![](https://www.infragistics.com/community/resized-image/__size/640x480/__key/communityserver-blogs-components-weblogfiles/00-00-00-09-43/3051.pic7.png) | ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSnqVA6UCiNrcDd-wcyMNv0CxVAPGuNuY8cbf_vjq-h1s6Ck4TE) |
| ![](https://hahoangv.files.wordpress.com/2016/05/tumblr_nnzn556v7f1qc0howo3_1280.png?w=816&h=9999) | ![](http://tauphik.com/blog/images/communication-between-angular4-components_tauphik.jpg) |
| ![](https://image.slidesharecdn.com/angular2designpatterns-161006011455/95/angular-2-design-patterns-6-638.jpg?cb=1476481612) | ![](https://image.slidesharecdn.com/angular2designpatterns-161006011455/95/angular-2-design-patterns-9-638.jpg?cb=1476481612) |

$event is a DOM event object, with properties such as target and target.value.

<img src="https://angular.io/generated/images/guide/event-binding/syntax-diagram.svg" alt="Syntax diagram" width="600" height="125">

#### [Interpolation {{...}}](https://angular.io/guide/template-syntax#interpolation-)

Interpolation refers to embedding expressions into marked up text. By default, interpolation uses as its delimiter the double curly braces, {{ and }}.

> However, interpolation is a special syntax that Angular converts into a property binding.
>
> If you'd like to use something other than {{ and }}, you can configure the interpolation delimiter via the interpolation option in the Component metadata.
