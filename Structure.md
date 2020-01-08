# Structure
At first glance, the scouting app may seem like a huge maze of files and directories, but it is actually structured based off of Microsoft's [ASP.NET MVC](https://dotnet.microsoft.com/apps/aspnet/mvc). 
## ASP.NET MVC
MVC stands for Model, View, and Controller. **Models** are classes that store data that can get passed around. **Views** are the actual web pages that are shown to the user (Except instead of HTML they use [Razor HTML](https://www.w3schools.com/asp/webpages_razor.asp)). **Controllers** are classes that provide the views for the user and handle the models that get sent to and from the user. In addition to models, views, and controllers, there are also repositories and services. **Repositories** manage the connection between the service and the SQL database. **Services** manage the connection between the controller and the repository.
## Blitz Scouter's Filesystem
* wwwroot - All of the files used by the Views' HTML
* Controllers
  * MainController.cs - Manages all of the views the scouters view
  * TeamController.cs - Manages all of the views used for team lookup
  * RoundController.cs - Manages all of the views used for match lookup
* Models
  * BSMatch.cs - Stores each team on the blue or red alliance.
  * BSContext.cs - Used for passing database data to the controller, service, and repository.
  * BSMatch.cs - Stores the averages for each team for an upcoming match.
  * BSRaw.cs - Stores the raw data entered in by a scouter.
  * BSTeam.cs - Stores basic team data for later viewing.
  * BSConfig.cs - Stores configuration data. (See "Configuration" for more info)
* Repository
  * BSRepo.cs - The main repository class.
* Services
  * BSService.cs - The main service class.
* Views
  * Main
    * Index.cshtml - The main index page.
    * Scout.cshtml - The scouting page.
    * Data.cshtml - The data upload success page.
  * Team
    * Index.cshtml - The team lookup form.
    * Scout.cshtml - The team information form.
  * Round
    * Index.cshtml - The match lookup form.
    * Scout.cshtml - The match overview page.
* config.txt - Configuration files. (See "Configuration" for more info)

Any other unlisted file is most likely put there by Visual Studio and is untouched by New Berlin Blitz.