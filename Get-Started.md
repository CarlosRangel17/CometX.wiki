### Contents

| Page| Description | 
| --- | --- | 
| [What is CometX?](https://github.com/CarlosRangel17/CometX/wiki/Get-Started#what-is-cometx) | Learn about the project, how it fits into your application and the various features that are offered out of the box. | 
| [Getting Started with CometX](https://github.com/CarlosRangel17/CometX/wiki/Getting-Started-with-CometX) | This is a quick start sample using CometX with minimal dependencies. Here you are guided through steps of connecting a SQL Server instance and demonstrating the fundamental data accessing operations of CometX. | 
| Nugets | Learn about the Nuget Packages currently offered and planned with this project |

# What is CometX? 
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

# Getting Started with CometX 
### Overview
* Install .Net 
* Create your app 
* Add package reference to CometX and restore (update/download) the project packages.  
* Open your IDE (Visual Studio, VS Code, etc.)
* Data Access Demo 

<hr/> 

This is a quick start sample with minimal dependencies. It is meant to help new and seasoned .Net developers.

This will take you through steps of connecting to a SQL Server instance and demonstrating the fundamental data accessing operations of CometX. 
### Install .Net
CometX works with .Net Framework (from 4.5.1 upwards). You’ll need to have the .Net SDK installed.

Not sure which .Net SDK to download? - choose .Net Framework 4.8.

[Download .Net SDK](https://dotnet.microsoft.com/download)

### Create your app 
Create a project using the .Net CLI (below) OR create a project in Visual Studio
```
dotnet new console -o CometXSample
cd CometXSample
```
 
### Installation 
The CometX project currently offers one package for users of .Net Framework (v4.5.1 or greater). See [Future Plans](https://github.com/CarlosRangel17/CometX/wiki/Future-Plans) for .Net Core packages. 

To install the latest version, we strongly recommend that you use [NuGet](https://www.nuget.org/packages/CometX/) to add CometX to your project:

``` 
PM > Install-Package CometX -Version 1.6.2 
```

### What's included? 
#### Main Libraries 
| Project Source | Nuget Package | Description | 
| --- | --- | --- |
| CometX.Attributes | ![image](https://user-images.githubusercontent.com/11052295/71768303-9ec9e080-2eda-11ea-81f2-4b7eecb43294.png) |  |
| CometX.Entities | ![image](https://user-images.githubusercontent.com/11052295/71768303-9ec9e080-2eda-11ea-81f2-4b7eecb43294.png) | Words, words, words |
| CometX.Repository | ![image](https://user-images.githubusercontent.com/11052295/71768303-9ec9e080-2eda-11ea-81f2-4b7eecb43294.png) | Words, words, words |
| CometX.Service | ![image](https://user-images.githubusercontent.com/11052295/71768303-9ec9e080-2eda-11ea-81f2-4b7eecb43294.png) | Words, words, words |

### Data Access Demo
#### Full sample code for Program.cs. See below for a fuller explanation of each step.
```csharp
using System;
using CometX.Service;
using CometX.Simulation.Models;

namespace CometX.Simulation
{
    class Program
    {
        static void Main(string[] args)
        {
            try
            {
                // This sample shows how to connect to a SQL Server instance using CometXService 
                // and perform basic data accessing operations.

                // First we need to generate an instance of CometXService, using the connection key in our App.config 
                // For this sample, we’ll use a custom connection key `SampleConnection`, but for your own project 
                // you’ll need to configure your own App.config i.e. connection keys.
                CometXService _service = new CometXService("SampleConnection");

                // Retrieve all records from a table, to do that, we can execute the GetAll<T> method where 'T' is a 
                // reference type class that must also match the table name in our database. 
                // For this example, assume we have a table called "User" and we'd like to retrieve all records from the "User" table: 
                var records = _service.GetAll<User>();
                Console.WriteLine($"Number of Users: {records.Count}");

                // Add a new record to a table, to do that, we can execute the Insert method where 'T' is a 
                // reference type class that must also match the table name in our database. 
                // For this example, assume we have a table called "User" and we'd like insert a new "User" record. 
                User newUser = new User
                {
                    CreatedOn = DateTime.Now,
                    Name = "Carlos Rangel",
                    Password = "12345",
                    IsActive = true
                };

                _service.Insert(newUser);

                // Update a record 

                // Delete a record 
            }
            catch (Exception ex)
            {
                string message = ex.Message;

                while (ex.InnerException != null)
                {
                    ex = ex.InnerException;
                    message += ex.Message;
                }

                throw new Exception(message);
            }
        } 
    }
}
```

```csharp

using System;
using CometX.Attributes;
using CometX.Attributes.RelationalDBAttributes;

namespace CometX.Simulation.Models
{
    public class User
    {
        [PrimaryKey]
        public int Id { get; set; }
        public DateTime CreatedOn { get; set; }
        [DBColumn("FullName")]
        public string Name { get; set; }
        [PropertyNotMapped]
        public string AvatarUrl { get; set; }
        public string Password { get; set; }
        [Flag]
        public bool IsActive { get; set; }
    }
}
```


<hr/>

### Next
* See next [The CometX Tour](https://github.com/CarlosRangel17/CometX/wiki/The-CometX-Tour)
* Go [Back](https://github.com/CarlosRangel17/CometX/wiki/Home)

<br/>