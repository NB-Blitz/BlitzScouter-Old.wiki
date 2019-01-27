# Coding Blitz Scouter
Files in Visual Studio are structured using the following directories:
## WWWRoot
Stores extra files necesary on the server such as the...
- Images
- CSS
- Javascript
- Fonts
- Favicon

## Controllers
These handle incoming http and https requests and respond with the corresponding view.

Blitz Scouter uses 1 'MainController' to handle all 3 scouting views. In addition, it handles excel sheet generation once the user reaches the 'Data' page.
## Models
These store data between the server and client.

Blitz Scouter uses 1 model to store all scouting data throughout each loop through scouting. This model is titled 'Data Model'.
## Views
These are the html files that are shown on the front end. These use a language called Razor which is html but with corresponding C#.

Blitz Scouter uses 3 Views; Data, Index, and Scout. Index is the front page of scouting, Scout is where you mainly enter data, and Data is the data upload success page. All 3 views instensiate an _Layout page which holds the base tags such as the <head> and <html> tags.