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

