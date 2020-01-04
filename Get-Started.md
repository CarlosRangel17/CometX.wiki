### Overview

* About CometX 
* Features
<hr/> 

### About CometX 
CometX allows you to use your own domain classes to represent the model that CometX relies on to perform any number of data accessing requirements such as querying, change tracking, and updating functions. 

CometX was built upon [Microsoft.Data.ApplicationBlocks](https://www.nuget.org/packages/Microsoft.ApplicationBlocks.Data/) with [Code First](https://www.entityframeworktutorial.net/code-first/what-is-code-first.aspx) practices in mind, which leverages a programming pattern referred to as "[convention over configuration](https://markheath.net/post/convention-over-configuration)" (or coding by convention)

CometX is being developed targeting net451, and plans to target netcore 2.1 are expected in the near future; ultimately, CometX is targeting compatibility among all operating systems (Windows, Linx, MacOS) by 06/01/2020 - see [Future Plans]() for more information. 

The following figure illustrates where CometX fits into your application. 
![CometX Architecture Backsplash](https://user-images.githubusercontent.com/11052295/71771649-51faff80-2f04-11ea-9245-2986587abf06.png)

As per the above figure, CometX fits between the business entities (domain classes) and the database. It saves data stored in the properties of business entities and also retrieves data from the database and converts it to business entities objects automatically. 

### Features 
* **Seamless "Plug-and-Play"**: CometX allows seamless connection to any server/database upon creating an instance of the `CometXRepository` class or `CometXService` class.   
* **Domain-Driven Design Modelling**: CometX allows us to use our own domain classes to represent the model that CometX relies on to perform any number of data accessing requirements. 
* **Data Annotations**: CometX offers data annotation tools to help configure any data mapping preferences. 
* **Querying**: CometX allows us to use LINQ queries (C#/VB.NET) to retrieve data from the underlying database. The database provider will translate the LINQ queries to the database-specific query language (.e.g SQL for a relational database). CometX also allows us to execute raw SQL queries to the database. 
* **Saving**: CometX executes INSERT, UPDATE, and DELETE commands to the database based on the changes occurred to your entities when you call the `Insert()`, `Update`, and/or `Delete` methods, respectively. 
* **Built-in Conventions**: CometX follows conventions over the configuration programming pattern. 
* **(Coming Soon) Caching**: CometX will include first level of caching out of the box. So, repeated querying will return data from the cache instead of hitting the database. 
* **(Coming Soon) Migrations**: CometX will provide a set of migration commands that can be executed on the NuGet Package Manager Console or the CLI to create or manage underlying database Schema. 

<hr/>

### Next
* See next [Getting Started with CometX](https://github.com/CarlosRangel17/CometX/wiki/Getting-Started-with-CometX)
* Go [Back](https://github.com/CarlosRangel17/CometX/wiki/Get-Started)

<br/>


### Contents

| Page| Description | 
| --- | --- | 
| [What is CometX?](https://github.com/CarlosRangel17/CometX/wiki/What-is-CometX%3F) | Learn about the project, how it fits into your application and the various features that are offered out of the box. | 
| [Getting Started with CometX](https://github.com/CarlosRangel17/CometX/wiki/Getting-Started-with-CometX) | This is a quick start sample using CometX with minimal dependencies. Here you are guided through steps of connecting a SQL Server instance and demonstrating the fundamental data accessing operations of CometX. | 
| Nugets | Learn about the Nuget Packages currently offered and planned with this project |

<hr/>

### Next
* See next [The CometX Tour](https://github.com/CarlosRangel17/CometX/wiki/The-CometX-Tour)
* Go [Back](https://github.com/CarlosRangel17/CometX/wiki/Home)

<br/>