**Sample**

* Client class name: DataClient
* TypeScript file name: serviceClients.ts

**Additional settings**

- **BaseUrlTokenName**
- **HttpClass:** Http | HttpClient
 
First create an NgModule with the generated services:

```javascript
import { NgModule } from '@angular/core';
import { HttpModule } from '@angular/http';
import { SampleDataService } from './services';

@NgModule({
    imports: [
        HttpModule
    ],
    providers: [
        SampleDataService
    ]
})
export class ServicesModule {
}
```

Usage in an Angular component via dependency injection: 

```javascript
import { Component } from '@angular/core';
import { SampleDataService, WeatherForecast } from '../../services';

@Component({
    selector: 'fetchdata',
    templateUrl: './fetchdata.component.html'
})
export class FetchDataComponent {
    public forecasts: WeatherForecast[];

    constructor(sampleDataService: SampleDataService) {
        sampleDataService.weatherForecasts().subscribe(result => {
            this.forecasts = result;
        });
    }
}
```

Extension code which is needed when `UseTransformOptionsMethod` or `UseTransformResultMethod` is enabled is shown below.  

**HttpClass:** Http

```typescript
import { Observable } from 'rxjs/Observable'; // ignore
import { Response, RequestOptionsArgs } from '@angular/http'; // ignore

export class MyBaseClass {
    protected transformOptions(options: RequestOptionsArgs) {
        return Promise.resolve(options);
    }

    protected transformResult(url: string, response: Response, processor: (response: Response) => any): Observable<any> {
        return processor(response);
    }
}
```
**HttpClass:** HttpClient

```typescript
export class ServiceBase {
    protected transformOptions(options: any) {
        return Promise.resolve(options);
    }

    protected transformResult(url: string, response: HttpResponse<Blob>, processor: (response: HttpResponse<Blob>) => any): Observable<any> {
        return processor(response);
    }
}
```

[Sample project](https://github.com/NSwag/NSwag/tree/master/src/NSwag.Sample.NetCoreAngular)
