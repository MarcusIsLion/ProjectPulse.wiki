# Documentation of `type.json`

The file `type.json` contains information about a project. This file can be edited manually to adjust project parameters, such as site type, current state, visibility and programming languages used.

## File structure

The file is structured in JSON format and contains the following keys:

### Key: type<br />
- **Description**: <br />
     Defines the type of project. <br />
- **Example**:<br />
     "type": "Game website"<br />

### Key: state<br />
- **Description**: <br />
     Represents the current status of the project. <br />
- **Possible values**:<br />
     1. "Stoped": The project is abandoned.<br />
     2. "Standby": The project is paused. <br />
     3. "Development": The project is in development. <br />
     4. "Finished": The project is complete. <br />
- **Example**:<br />
    "state": "StandBy"<br/>

### Key: visual<br />
- **Description**: <br />
     Determines project visibility. <br />
- **Possible values**:<br />
     1. "hidden": The project is hidden. <br />
     2. "visible": The project is visible. <br />
- **Example**:<br />
     "visual": "hidden"<br/>

### Key: language<br />
- **Description**: <br />
    Lists the programming languages used in the project. <br />
- **Possible values**:<br />
    - String listing one or more programming languages, separated by slashes (/). <br />
- **Example**:<br />
    "language": "PHP/HTML/CSS/JS/SQL"<br /><br />


### So this is in complete example for the file "type.json":<br />
{<br />
    "type": "Game website",<br/>
    "state": "Standby",<br/>
    "visual": "hidden",<br/>
    "language": "PHP/HTML/CSS/JS/SQL"<br />
}
