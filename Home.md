# ✪ Angular 5 & .Net Web API Car Rental Web Service

![](https://github.com/YoniProbeh/RentalAPI/blob/master/Client/src/img/overview-min.gif?raw=true)

This Application Is Designed To Resemble A Functional Car Rental Agency Web Service, Allowing Customers To Browse Company Merch, Login And Process Orders Online.

The Application Consists Of 2 Separate Projects: Client: Angular 5 & Bootstrap | Server: .Net Web API & Entity Framework.

### Conventions Practiced In This Project:
**1. Client:**
* Inheritance Throughout The Entire Application
* Generics via `TModel where TModel : Model` (Reusable Controllers)
* Asynchronous Tasks via Awaited Promises
* Error Handling via Message Service

**Server:**
* Inheritance Throughout The Entire Application
* Generic Context Managers: `IEnumerable<TModel> result = await this.Context.Set<TModel>).Where(predicate).ToListAsync();`
* Custom Attributes
* Interfaces & Generic Interfaces
* Working With Enums
* Asynchronous Tasks
* Code-First Database - Initializing An Entire Database Based Only On Enums, Their Custom Attributes & Inherited Properties


