> A module is a self contained, atomic instance on which operations can applied to provide information for actors, read information from actors, alter the real world mechanically or be altered mechanically.

Modules have to be well defined before they may be implemented. A definition of a module is merely a description of what it is going to do and not how it is going to do it.

# Module requirements
<sup>Modules that do not abide to these requirements may not be placed under the *Modules* and *Modules to be refined* lists</sup>

## Modules must be:
### Self contained
Modules may not rely on the existence of another module or external hardware.<br>Id est, a module must not have composite relations with other modules.

### Indivisible
Modules must not be able to be split into two or more modules and still be able to conform to all module requirements.

### Results wielding
All operations on a module's interface must alter the state of the module, the state of the real world or mutate information.

# Trello module description requirements
<sup>Modules that do not abide to these requirements may not be placed under the *Modules* list</sup>

# Modules on Trello
## Trello descriptions must have a:
The module description and interface descriptions both need to be placed in the module card description on Trello.
A bullet list has to be used to list the input and output.

### Description
Modules must be briefly described. The description must tell something about it's applications and what it must and must not do.

### Interface description
Interfaces must be described via the black box principle. Only the operations on a module and the results of these may be described. The implementation may not be described in this section. The interface is divided in two parts:

#### Input
The input description contains all data or actions that is necessary for the module to react to and work with.
This includes the input it can get from other modules, e.g. The turn speed the motor controller should use.
But it also includes input like timers or temperature.

#### Output
The output description contains all data or actions that the module outputs. This includes the data a camera outputs, the LEDs that turn on, the input on the screens, etc.

<sup>All interfaces must have inputs _and_ outputs</sup>

## Trello descriptions may also include:

### Links to relevant projects
Optionally, a module can include a list to potentially relevant modules as reference. Paste links to relevant Trello-cards to link the project to the module, and vice versa: update the project to include a link to the module when adding projects to modules.

## Trello module description template
```
## Description
{Brief description}

## Input
- {Input0}
- {Input1}
- {InputN}

## Output
- {Input0}
- {Input1}
- {InputN}

## Relevant Projects
- {ProjectLink0}
- {ProjectLink1}
- {ProjectLinkN}
```