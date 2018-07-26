
### [Angular Update Guide](https://update.angular.io/)

> After the Update form Angular 2 to 4 these are changes.
* Rename your template tags to ng-template
* Replace any OpaqueToken with InjectionToken.
* If you call DifferFactory.create(...) remove the ChangeDetectorRef argument.
* Stop passing any arguments to the constructor for ErrorHandler
* If you use ngProbeToken, make sure you import it from @angular/core instead of @angular/platform-browser
* If you use TrackByFn, instead use TrackByFunction
* If you import any animations services or tools from @angular/core, you should import them from @angular/animations
* Replace ngOutletContext with ngTemplateOutletContext.
* Replace CollectionChangeRecord with IterableChangeRecord
* Anywhere you use Renderer, now use Renderer2
* If you use preserveQueryParams, instead use queryParamsHandling


---

> Angular 2

 * [Angular 2 Rendering Architecture](https://docs.google.com/document/d/1M9FmT05Q6qpsjgvH1XvCm840yn2eWEg0PMskSQz7k4E/mobilebasic)

<img alt="" src="https://docs.google.com/drawings/d/sE34__ICVqjX_nLigoMjnYg/image?parent=1M9FmT05Q6qpsjgvH1XvCm840yn2eWEg0PMskSQz7k4E&rev=268&h=450&w=522&ac=1" >

> Angular 4+

    import { CookieService } from 'ngx-cookie-service';

> Angular 6 Migration -[`.angular-cli.json to angular.json`](https://stackoverflow.com/q/50232874/5081877)


----

#### Angular Animate Example:

 * [CURD operation of a product](http://jasonwatmore.com/post/2017/04/19/angular-2-4-router-animation-tutorial-example)  with animation effect. [Plunker](http://plnkr.co/edit/kKjIYx?p=preview)
 * [Creating sliding side navigation](https://blog.thecodecampus.de/angular-2-animate-creating-sliding-side-navigation/)

----

##### Additional Libraries 

 * [ngx-charts](https://swimlane.gitbook.io/ngx-charts/) « Declarative Charting Framework for Angular2 and beyond! [`Demos`](https://swimlane.github.io/ngx-charts/#/ngx-charts/bar-vertical)
