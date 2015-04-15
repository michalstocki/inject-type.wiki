Welcome to the inject-type wiki!
# Dependency injection API contepts

## Typescript
For the TypeScript projects, intect-type API may have three different API forms. The new opportunities come with the decorators introduced in TypeScript 1.5

For all examples below we assume following dependencies to be defined:

```typescript
class AlertService {

  public showAlert(text:string):void {
    alert(text);
  }
}

class ConsoleLogger {

  public log(text:string):void {
    console.log(text);
  }
}
```

### global `inject` method (concept from Readme)

```typescript
class Notifier {

  private alertService:AlertService = inject(AlertService);
  private consoleLogger:ConsoleLogger = inject(ConsoleLogger);

  public warn(details:string):void {
    this.alertService.showAlert(details);
  }
}

var notifier:Notifier = inject(Notifier);
```

### TypeScript 1.5 decorator for each property.
```typescript
class Notifier {

  @inject(AlertService)
  private alertService:AlertService;
  @inject(ConsoleLogger)
  private consoleLogger:ConsoleLogger;

  public warn(details:string):void {
    this.alertService.showAlert(details);
  }
}

var notifier:Notifier = inject(Notifier);
```

### TypeScript 1.5 decorator for constructor (most common way to DI)
```typescript
class Notifier {

  @inject(AlertService, ConsoleLogger);
  constructor(
    private alertService:AlertService,
    private consoleLogger:ConsoleLogger
  ) {
  }

  public warn(details:string):void {
    this.alertService.showAlert(details);
  }
}

var notifier:Notifier = typeInject.resolve(Notifier);
```
## CoffeeScript
In CoffeeScript we would like to achieve neat API (as less distracting as possible).

In all examples below we assume following dependencies to be defined:
```coffeescript
class AlertService

  showAlert: (text) ->
    alert(text)

class ConsoleLogger

  log: (text) ->
    console.log(text)
```
### Injecting to private class variables
```coffeescript
class Notifier

  alertService = consoleLogger = null # initializing variables in the class scope
  
  constructor: (inject) ->
    alertService = inject(AlertService)
    consoleLogger = inject(ConsoleLogger)

  warn: (text) ->
    alertService.showAlert(text)
```
The approach above allows to hide injected dependencies in the class scope. Avoiding assingments to `this` results in much better isolation. The code above complies to following JavaScript code:
```javascript
var Notifier;

Notifier = (function() {
  var alertService, consoleLogger;

  alertService = consoleLogger= null;

  function Notifier(inject) {
    alertService = inject(AlertService);
    consoleLogger= inject(ConsoleLogger);
  }

  Notifier.prototype.warn = function(text) {
    return alertService.showAlert(text);
  };

  return Notifier;

})();
```