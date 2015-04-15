Welcome to the inject-type wiki!
# Dependency injection API contepts

## Typescript
For the TypeScript projects, intect-type API may have three different API forms.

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

### global `incject` method (concept from Readme)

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