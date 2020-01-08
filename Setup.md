# Setup
This setup is for hosting your own server for the Blitz Scouting app.
## Requirements
* A host system running Windows 7 SP1 or Windows Server 2008 or newer
* [.Net Core 2.2 (ASP.NET Core Runtime 2.2.8)](https://dotnet.microsoft.com/download/dotnet-core/2.2)
* Administrative Privileges on the System
## Setup
### Enabling IIS
If not already enabled, you can enable IIS through windows features. If already enabled such as on Windows Server operating systems, skip to "Setting Up IIS"
1. Open the start menu and search "Windows Features"
2. Select "Turn Windows Features on or off"
3. Scroll and make sure "Internet Information Services" is checked
4. Select ok and confirm
### Setting up IIS
Now its time to setup IIS.
1. Open the start menu and search "IIS"
2. Select "Internet Information Services (IIS) Manager"
3. Expand the menu with your computer on the left column titled "Connections"
4. Expand the menu titled "Sites"
5. Right-click "Default Web Site"
6. Go to Manage Website > Stop
7. Right-click "Sites"
8. Select "Add Website"
9. Hit the ... under the physical path and select the root folder of the most recent release (you can download the most recent release [here](https://github.com/NB-Blitz/BlitzScouter/releases).
10. Change the port to 80 and the site name to whatever you please
11. Select ok and confirm
The app should now be hosting at "http://localhost/". You can port-forward the device to allow users outside the network to use the app. Go to "http://localhost/Team" to access team-lookup or "http://localhost/Round" to access match-lookup.
### Configuration
Located in the root directory is a file called config.txt. This is your configuration file. Go to [Configuration](https://github.com/NB-Blitz/BlitzScouter/wiki/Configuration) to view more information about configuration. Note: in order to use features such as match-lookup, you are required to configure information for the blue alliance integration.