### Overview

* Package Installation 
* Main Libraries 
<hr/> 

### Package Installation 
The CometX project currently offers one package for users of .Net Framework (v4.5.1 or greater). See [Future Plans](https://github.com/CarlosRangel17/CometX/wiki/Future-Plans) for .Net Core packages. 

To install the latest version, we strongly recommend that you use [NuGet](https://www.nuget.org/packages/CometX/) to add CometX to your project:

``` 
PM > Install-Package CometX -Version 1.6.2 
```

### Main Libraries 
| Project Source | Nuget Package | Description | 
| --- | --- | --- |
| CometX.Attributes | ![image](https://user-images.githubusercontent.com/11052295/71768303-9ec9e080-2eda-11ea-81f2-4b7eecb43294.png) | The Attributes library can be broken into<br/>two categories: 1-Property, & 2-Relational.<br/>Both are used to add metadata to class<br/>properties which the CometX Project can<br/>utilize for a range of query & property<br/>operations. |
| CometX.Entities | ![image](https://user-images.githubusercontent.com/11052295/71768303-9ec9e080-2eda-11ea-81f2-4b7eecb43294.png) | The Entities library contains predefined<br/>model's that are purposed for a variety of<br/>modelling requirements such as<br/>entity identifier mapping, folder/file mapping, and<br/>table/pagination modelling.  |
| CometX.Repository | ![image](https://user-images.githubusercontent.com/11052295/71768303-9ec9e080-2eda-11ea-81f2-4b7eecb43294.png) | The Repository library houses the ORM-related functions<br/>and utilities that allow CometX to meet a variety of data<br/>access requirements. This library connects to the underlying<br/>ADO.NET data provider using Connection Strings.  |
| CometX.Service | ![image](https://user-images.githubusercontent.com/11052295/71768303-9ec9e080-2eda-11ea-81f2-4b7eecb43294.png) | The Service library is a CometX factory that implements upon <br/>the CometX project: `CometX.Repository`, `CometX.Attributes`,<br/>and `CometX.Entities`. This factory translates your LINQ into<br/>raw SQL queries to perform a variety of data accessing<br/>requirements. |

<hr/> 

### Next 
* See next [Nugets](https://github.com/CarlosRangel17/CometX/wiki/Nuget-Packages)
* Go [Back](https://github.com/CarlosRangel17/CometX/wiki/Get-Started)

<br/>