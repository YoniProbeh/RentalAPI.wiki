# Angular 5 & .Net Web API Rental Web Service

![](https://github.com/YoniProbeh/RentalAPI/blob/master/Client/src/img/overview-min.gif?raw=true)

This Application Is Designed To Resemble A Functional Car Rental Agency Web Service, Allowing Customers To Browse Company Merch, Login And Process Orders Online.

The Application Consists Of 2 Separate Projects: 
1. Client: Angular 5, TypeScript, HTML, CSS, Bootstrap
2. Server: C# OOP, .Net MVC Web API & Entity Framework (Code First)

### Conventions Practiced In This Project:
**1. Client:**
* Sharing Properties & Functionality via Inheritance
* Asynchronous Tasks via Awaited Promises
* Error Handling via Custom Message Handler

**Server:**
* Sharing Properties & Functionality via Inheritance 
* Generic Context Managers: 
`IEnumerable<TModel> result = await this.Context.Set<TModel>).Where(predicate).ToListAsync();`
* Interfaces & Generic Interfaces
* Working With Enums
* Generic Enum via `MyEnum<TEnum>` && Custom Enum Methods
* Custom Attributes
* Asynchronous Tasks
* Code-First Database && Initializing An Entire Database Based Only On Enums, Their Custom Attributes & Inherited Properties - With A Single `for` Loop For Each `DBContext`

