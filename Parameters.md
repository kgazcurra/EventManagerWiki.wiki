The event parameters are **pieces of information that can be** (optionally) **sent when triggering an event**.

[[https://github.com/kgazcurra/EventManagerWiki/blob/master/ConfigWindow_Parameters.PNG|alt=Parameters]]

## Types

There are many types of parameters.

Boolean
Int
Float
String

#### GameObject
For this type of parameter, the **default value** cannot be set. It will always be **null** as default.

#### Custom
Custom parameters refer to every other possible type: Quaternions, Vector3, Vector2, or a class type you made on your own. For this to work, **when you receive the parameter you have to cast it to whatever type it is**. In the section "LINK" you will find examples on how to receive this parameter type.

For this type of parameter, the **default value** cannot be set. It will always be **null** as default.

## Add Parameter

Adding a Parameter is as simple as it is to add an event. Just unfold your event settings, and press the "+Parameter" button.

[[https://github.com/kgazcurra/EventManagerWiki/blob/master/EventManager_AddParam.gif|alt=Adding Parameters]]

## Remove Parameter

To remove a Parameter, you have to first unfold the Event, unfold the "Parameters" and press the "-" button at the right side of the Parameter's name you want to remove.

[[https://github.com/kgazcurra/EventManagerWiki/blob/master/EventManager_RemoveParam.gif|alt=Removing Parameters]]

## Default Value