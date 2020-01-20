### Overview
* Install .Net 
* Create your app 
* Add package reference to CometX and restore (update/download) the project packages.  
* Open your IDE (Visual Studio, VS Code, etc.)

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

<hr/>

### Next
* See next [Getting Started with CometX - Part II](https://github.com/CarlosRangel17/CometX/wiki/Getting-Started-with-CometX-Part-II)
* Go [Back](https://github.com/CarlosRangel17/CometX/wiki/Get-Started)

<br/>
