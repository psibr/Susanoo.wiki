####What is Susanoo
Susanoo is a wrapper around ADO.NET that uses a .NET feature called Expression Trees. 
This allows for compiling code on-the-fly to map query results to POCOs or dynamic objects. 
Projects like this are often known as MicroORMs.

####How does it perform
Quite exceptionally fast. [Benchmarks](https://github.com/StackExchange/dapper-dot-net/pull/217) have shown Susanoo is a top contender in the MicroORM space on par with PetaPOCO and Dapper, about the same as Dapper and a tad bit faster than PetaPOCO.

####Why Susanoo is the MicroORM of choice
* Separation of command definition and execution
* Simple and straightforward features
* Absolutely no IL, we use Expression Trees instead which are much easier to follow
* Result caching (the core team of Dapper has explicitly chosen not to support this)
* Easily extensible (checkout Susanoo.SqlServer and Susanoo.Json in this repo or on NuGet!)