##What is Susanoo
Susanoo is a wrapper around ADO.NET that uses a .NET feature called Expression Trees. 
This allows for compiling code on-the-fly to map query results to POCOs or dynamic objects. 

Projects like this are often known as MicroORMs.

###How does it perform
[Benchmarks](https://github.com/StackExchange/dapper-dot-net/pull/217) have shown Susanoo is a top contender in the MicroORM space on par with PetaPOCO and Dapper, about the same as Dapper and a tad bit faster than PetaPOCO on both of my test platforms (Lenovo W530 Intel Core i7 & AMD FX8350 8-Core @ 4.6GHz).

###Why Susanoo is a good choice of MicroORM 
* Separation of command definition and execution
* Simple and straightforward features
* Absolutely no IL, we use Expression Trees instead which are much easier to follow
* Result caching (the core team of Dapper has explicitly chosen not to support this)
* Easily extensible (checkout Susanoo.SqlServer in this repo or on NuGet!)
* Commands are composable and intuitive, separate interfaces for building a command and back-end structure make using Susanoo as simple as using IntelliSense. 