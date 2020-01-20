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

### Add package reference to CometX and restore (update/download) the project packages.  
```
dotnet add package Install-Package CometX -Version 1.6.2 
dotnet restore
```

### 4. Open your IDE (VS Code, Visual Studio etc)
Visual Studio Code or Visual Studio are both good choices for .Net development. Other good IDE’s are also available (Jet Brains Rider for instance). 

Now, open the Program.cs file in the editor.

### Data Access Demo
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
