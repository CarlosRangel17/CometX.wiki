### Overview
* Install .Net 
* Create your app 
* Add package reference to CometX and restore (update/download) the project packages.  
* Open your IDE (Visual Studio, VS Code, etc.)
* Data Access Demo 
* Demo Code - Full Explanation

<hr/> 

This is a quick start sample with minimal dependencies. It is meant to help new and seasoned .Net developers.

This will take you through steps of connecting to a SQL Server instance and demonstrating the fundamental data accessing operations of CometX. 
### 1. Install .Net
CometX works with .Net Framework (from 4.5.1 upwards). You’ll need to have the .Net SDK installed.

Not sure which .Net SDK to download? - choose .Net Framework 4.8.

[Download .Net SDK](https://dotnet.microsoft.com/download)

### 2. Create your app 
Create a project using the .Net CLI (below) OR create a project in Visual Studio
```
dotnet new console -o CometXSample
cd CometXSample
```

### 3. Add package reference to CometX and restore (update/download) the project packages.  
```
dotnet add package Install-Package CometX -Version 1.6.2 
dotnet restore
```

### 4. Open your IDE (VS Code, Visual Studio etc)
Visual Studio Code or Visual Studio are both good choices for .Net development. Other good IDE’s are also available (Jet Brains Rider for instance). 

Now, open the Program.cs file in the editor.

### 5. Data Access Demo
#### Full sample code for Program.cs. See below for a fuller explanation of each step.
```csharp
using System;
using System.Linq;
using System.Collections.Generic;
using CometX.Service;
using CometX.Simulation.Models;
using CometX.Entities.TableEntity;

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
                List<User> users = _service.GetAll<User>();
                Console.WriteLine($"Number of Users: {users.Count}");

                // Retrieve a sorted list of records from a table, to do that, we can execute the GetSortedTable<T>
                // method where 'T' is a reference type class that must also match the table name in our database. 
                // Additionally, you can specify the direction, column, and query condition for a curated result list. 
                users = _service.GetSortedTable<User>(SortDirection.Descending, "Id", x => x.IsActive == true);
                Console.WriteLine($"Number of active Users: {users.Count}");

                // Retrieve the 1st record from a table, to do that, we can execute the FirstOrDefault<T> method 
                // where 'T' is a reference type class that must also match the table name in our database. 
                User firstUser = _service.FirstOrDefault<User>();
                _service.Update(firstUser);
                Console.WriteLine("First user record:\n",
                    $"Name:{firstUser.Name}\n",
                    $"Password:{firstUser.Password}\n",
                    $"IsActive:{firstUser.IsActive}\n");

                // Add a new record to a table, to do that, we can execute the Insert method where 'T' is a 
                // reference type class that must also match the table name in our database. 
                // For this example, assume we have a table called "User" and we'd like insert a new "User" record. 
                User newUser = new User
                {
                    //Id = 0,
                    CreatedOn = DateTime.Now,
                    Name = "Carlos Rangel",
                    Password = "12345",
                    IsActive = false
                };

                _service.Insert(newUser);
                Console.WriteLine("Insert new user:\n", 
                    $"Name:{newUser.Name}\n",
                    $"Password:{newUser.Password}\n",
                    $"IsActive:{newUser.IsActive}\n");

                // Update a record on a table, to do that, we can execute the Update method where 'T' is a 
                // reference type class that must also match the table name in our database. 
                // For this example, we can use the _service.GetSortedTable method to query for a sorted list 
                // of "User" records in descending order by "Id", then we can grab the 1st record on that list
                List<User> existingUsers = _service.GetSortedTable<User>(SortDirection.Descending, "Id", x => x.CreatedOn == newUser.CreatedOn);
                User existingUser = existingUsers.FirstOrDefault();
                existingUser.Password = "56789";
                existingUser.Name = "Carlos Ramon Rangel";

                _service.Update(existingUser);
                Console.WriteLine("Update existing user:\n",
                    $"Name:{existingUser.Name}\n",
                    $"Password:{existingUser.Password}\n",
                    $"IsActive:{existingUser.IsActive}\n");

                // Mark an existing record active/inactive on a table when you use the [Flag] attribute;
                // this attribute is defined in the CometX.Attributes library. 
                // To perform the MarkActive feature, we can execute the MarkActive method which follows 
                // the 'T' reference type class convention.
                Console.WriteLine("Existing user active status:\n",
                    $"Name:{existingUser.Name}\n",
                    $"IsActive:{existingUser.IsActive}\n");
                _service.MarkActive<User>(existingUser.Id);

                // Retrieve an existing record by Id when you follow a CometX-recommended DDD, which
                // advocates defining a class proeprty: Id, and is understood as the [PrimaryKey] property. 
                // To perform the Get By Id feature, we can execute the GetById method which follows 
                // the 'T' reference type class convention. 
                // Ultimately, this method will return a .Net object representing the User record 
                // where the object Id property is equal to the Id used in the GetById query. 
                existingUser = _service.GetById<User>(existingUser.Id);
                Console.WriteLine("Existing user active latest status:\n",
                    $"Name:{existingUser.Name}\n",
                    $"IsActive:{existingUser.IsActive}\n");

                // Delete a record on a table when you use the [PrimaryKey] attribute, to do that, 
                // we can execute the Delete method which follows the 'T' reference type convention. 
                // To perform the Delete feature, we can execute the Delete method on an object. 
                _service.Delete(existingUser);

                // Check if record(s) exist on a table when you use the Any method which follows 
                // the 'T' reference type class convention. 
                // To perform the check, we can execute the Any method and use a specific condition 
                bool userExists = _service.Any<User>(x => x.Id == existingUser.Id);
                Console.WriteLine("Check if user exists:\n",
                    $"User Id:{existingUser.Id}\n",
                    $"Exists:{userExists}\n");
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
### 6. Demo Code - Full Explanation 
#### Define the 'User' domain class 

For this example, we will be using a DDD (Domain-Driven Design) to interact with our database tables and will require a domain class reference to work with in our demo; further, a domain class reference will allow CometX the ability to map SQL query return-values to .Net properties defined in an entity class.

Let's assume our database contains a table definition for `dbo.User` with the following properties: 
```sql
/****** Object:  Table [dbo].[User]    Script Date: 1/19/2020 8:59:06 PM ******/
SET ANSI_NULLS ON
GO

SET QUOTED_IDENTIFIER ON
GO

CREATE TABLE [dbo].[User](
	[Id] [int] IDENTITY(1,1) NOT NULL,
	[CreatedOn] [datetime] NOT NULL,
	[FullName] [varchar](150) NOT NULL,
	[Password] [varchar](50) NOT NULL,
	[IsActive] [bit] NOT NULL,
PRIMARY KEY CLUSTERED 
(
	[Id] ASC
)WITH (STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO
```

Using CometX, we can leverage a defined entity class (or domain) to interface with our SQL database table `dbo.User`: 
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

Create a new C# file called `User.cs` under the folderspace `Simulation/Models` and paste the above class definition into your `User.cs` file. 

#### Start demo with the Program.cs 
First, we need to add our required namespaces for CometX:

```
using CometX.Service;
using CometX.Entities.TableEntity;
using CometX.Simulation.Models // Reference to our custom defined domain/model folder 
```

The next step is to create an instance of `CometXService` with a connection string key; this is defined in your applicable `Web.config` or `App.config` file. 
For this sample, we'll use a predefined connection string key 'SampleConnection', but for your own project you'll need to configure your own `Web.config` or `App config` files. 
```csharp
CometXService _service = new CometXService("SampleConnection");
```

#### Retrieving 'User' domain record(s)
Next, we can begin retrieving records from the `dbo.User` table using the `GetAll<T>` method:
```csharp
List<User> users = _service.GetAll<User>();
Console.WriteLine($"Number of Users: {users.Count}");
```
If we wanted to query for a sorted list of `dbo.User` records, we could use the `GetSortedTable<T>` method:
```csharp
_service.GetSortedTable<User>(SortDirection.Descending, "Id", x => x.CreatedOn == newUser.CreatedOn);

```
If we wanted to retrieve the first record from the `dbo.User` table, we could use the `FirstOrDefault<T>` method:
```csharp
User firstUser = _service.FirstOrDefault<User>();
_service.Update(firstUser);
Console.WriteLine("First user record:\n",
     $"Name:{firstUser.Name}\n",
     $"Password:{firstUser.Password}\n",
     $"IsActive:{firstUser.IsActive}\n");
```
#### Adding a 'User' domain record 


<hr/>

### Next
* See next [Nugets](https://github.com/CarlosRangel17/CometX/wiki/Nuget-Packages)
* Go [Back](https://github.com/CarlosRangel17/CometX/wiki/Get-Started)

<br/>
