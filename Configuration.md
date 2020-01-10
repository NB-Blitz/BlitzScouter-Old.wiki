# Configuration File
Located inside of the root folder of the Blitz Scouter filesystem is a file called **config.txt**. This file is used for the configuration of the scouting app in order to suit your needs. The configuration file is formatted so that each line is a property with arguments separated by commas (`{property},{arg1},{arg2},...`). For example, `header,Autonomous` would create a header while scouting that says "Autonomous".

## Example Configuration File
```
tba-api-key,ABCD1234
tba-comp,2019wimi
header,Autonomous
checkbox,Did Thing?,false
counter,How Many Things?,0,10
```
Sets the API key for the blue alliance integration to "ABCD1234", sets competition to the 2019 Wisconsin regional, creates a header called "Autonomous", creates a checkbox called "Did Thing?", and a counter that goes from 0-10 called "How Many Things".
## Coding
**BSConfig.cs** is a static class that contains most of the code used for configuration including `initilize();` that initializes and reads from the config located at the `private const string CONFIG_FILE_LOCATION;`.

## Properties
### Header
Header or title to place while scouting.
#### Syntax
`header,{text}`
#### Example
`header,Testy Doo`
Creates a header called "Testy Doo"
### Checkbox
A simple on or off checkbox to place while scouting.
#### Syntax
`checkbox,{text},{default value}`
#### Example
`checkbox,Is this an example?,true`
Creates a checkbox that says "Is this an example?" and sets it checked by default
### Counter
A counter that can be incremented or decremented while scouting. (Defaults to 0)
#### Syntax
`counter,{text},{minimum value},{maximum value}`
#### Example
`counter,Balls Thrown,0,10`
Creates a counter that says "Balls Thrown" with a minimum value of 0 and a maximum value of 10
### TBA API Key
Sets the API Key required for The Blue Alliance integration. In order to acquire a key, create an account on [TBA](https://www.thebluealliance.com/) and visit your [account dashboard](https://www.thebluealliance.com/account). On the page, scroll to "Read API Keys" and hit "Add New Key". Copy the value it gives you and paste it into the config file.
#### Syntax
`tba-api-key,{key}`
#### Example
`tba-api-key,S8EKS74364D84K5K8d648S8EK48DMS8X7RMRj8DIEM8DMmsy8EM8D9S9M3MCX8EM`
Sets API key to "S8EKS74364D84K5K8d648S8EK48DMS8X7RMRj8DIEM8DMmsy8EM8D9S9M3MCX8EM".
### TBA Competition
Sets the competition used for The Blue Alliance integration. To acquire your competition identifier, go to [TBA](https://www.thebluealliance.com/), search your competition and visit its page. On the URL, copy everything after the last "/". For example, if my URL was `https://www.thebluealliance.com/event/2019wimi`, I would use "2019wimi" as my competition identifier.
#### Syntax
`tba-comp,{id}`
#### Example
`tba-comp,2019wimi`
Sets your competition to the 2019 Wisconsin Regional.
### Description
A short span of text used for description of clarification.
#### Syntax
`desc,{description}`
#### Example
`desc,Would you like some cookies?`
Created a description span that says "Would you like some cookies?"