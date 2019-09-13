In this quick tutorial, we'll learn how to send HTTP GET requests from Angular to a backend API in your Angular 7/8 application using HttpClient.

Below are the quick steps you need to follow in order to send HTTP GET requests from Angular to a backend API.
1. Add the HttpClientModule to the imports array of your AppModule
2. Import the HttpClient into your service and add it to the constructor() params.
3. Using HttpClient to send HTTP Get request to backend API

This tutorial covers the steps to send HTTP GET requests from Angular to a backend API, illustrating them through the evolution of a small application that you can refer from https://www.javaguides.net/2019/06/spring-boot-angular-8-crud-part-3-develop-angular-8-crud-operations.html tutorial.

# 1. Add the HttpClientModule to the imports array of your AppModule
Add the HttpClientModule to the imports array of your AppModule:
```typescript
import { HttpClientModule } from '@angular/common/http';
```

```typescript
  imports: [
    BrowserModule,
    AppRoutingModule,
    FormsModule,
    HttpClientModule
  ]
```
Here is the complete code:
```typescript
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';
import { FormsModule } from '@angular/forms';
import { AppRoutingModule } from './app-routing.module';
import { AppComponent } from './app.component';
import { CreateEmployeeComponent } from './create-employee/create-employee.component';
import { EmployeeDetailsComponent } from './employee-details/employee-details.component';
import { EmployeeListComponent } from './employee-list/employee-list.component';
import { HttpClientModule } from '@angular/common/http';
@NgModule({
  declarations: [
    AppComponent,
    CreateEmployeeComponent,
    EmployeeDetailsComponent,
    EmployeeListComponent
  ],
  imports: [
    BrowserModule,
    AppRoutingModule,
    FormsModule,
    HttpClientModule
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }
```

# 2. Import the HttpClient into your service and add it to the constructor() params.
```typescript
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable } from 'rxjs';

@Injectable({
  providedIn: 'root'
})
export class EmployeeService {

  private baseUrl = 'http://localhost:8080/springboot-crud-rest/api/v1/employees';

  constructor(private http: HttpClient) { }
}

````
# 3. Using HttpClient to send HTTP Get request to backend API
```typescript
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable } from 'rxjs';

@Injectable({
  providedIn: 'root'
})
export class EmployeeService {

  private baseUrl = 'http://localhost:8080/springboot-crud-rest/api/v1/employees';

  constructor(private http: HttpClient) { }

  getEmployee(id: number): Observable<any> {
    return this.http.get(`${this.baseUrl}/${id}`);
  }
}
```
## GET request with strongly typed response
```typescript
interface Employee{
    firstName: string;
    lastName: string;
}

private baseUrl = 'http://localhost:8080/springboot-crud-rest/api/v1/employees';

getEmployee(id: number): Observable<Employee> {
    return this.http.get(`${this.baseUrl}/${id}`);
 }
```
## GET request with error handling
```typescript
this.http.get('http://localhost:8080/springboot-crud-rest/api/v1/employees').subscribe(
    data => this.firstName= data.firstName,
    error => console.error('There was an error!', error)
)
```

