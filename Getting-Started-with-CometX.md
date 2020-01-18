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
| CometX.Attributes | ![image](https://user-images.githubusercontent.com/11052295/71768303-9ec9e080-2eda-11ea-81f2-4b7eecb43294.png) | The Attributes library can be broken into two categories: <br/>1-Property, & 2-Relational. Both are used to add metadata<br/>to class properties which the CometX Project can utilize<br/>for a range of query & property operations. |
| CometX.Entities | ![image](https://user-images.githubusercontent.com/11052295/71768303-9ec9e080-2eda-11ea-81f2-4b7eecb43294.png) | The Entities library contains predefined model's that are<br/>purposed for a variety of modelling requirements such as<br/>entity identifier mapping, folder/file mapping, and<br/>table/pagination modelling.  |
| CometX.Repository | ![image](https://user-images.githubusercontent.com/11052295/71768303-9ec9e080-2eda-11ea-81f2-4b7eecb43294.png) | The Repository library houses the ORM-related functions<br/>and utilities that allow CometX to meet a variety of data<br/>access requirements. This library connects to the underlying<br/>ADO.NET data provider using Connection Strings.  |
| CometX.Service | ![image](https://user-images.githubusercontent.com/11052295/71768303-9ec9e080-2eda-11ea-81f2-4b7eecb43294.png) | The Service library is a CometX factory that implements upon <br/>the CometX project: `CometX.Repository`, `CometX.Attributes`,<br/>and `CometX.Entities`. This factory translates your LINQ into<br/>raw SQL queries to perform a variety of data accessing<br/>requirements. |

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
* Go [Back](https://github.com/CarlosRangel17/CometX/wiki/Get-Started)

<br/>
