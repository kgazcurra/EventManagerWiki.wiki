**This section is for those who have the full version of EventManager. Lite version does not support Parameters**

***

To start using the EventManager, first you have to **configure your events**. To do that, you can go to **KennethDevelops->EventManager Config**

[[https://github.com/kgazcurra/EventManagerWiki/blob/master/OpenConfig.PNG|alt=Open Configuration Window]]

And then the **Inspector** will show the configuration window. Here, you will immediately see all your **configured events**.

[[https://github.com/kgazcurra/EventManagerWiki/blob/master/ConfigWindow.PNG|alt=Configuration Window]]

## Getting Started

The event parameters are **pieces of information that can be** (optionally) **sent when triggering an event**.

Each parameter has a **name** to access to it, a **type** to determine the value type that it carries and a **default value** that dictates the value that the Parameter will carry in case it is not given any value when the event is triggered.

[[https://github.com/kgazcurra/EventManagerWiki/blob/master/ConfigWindow_Parameters.PNG|alt=Parameters]]

## Types

There are many types of parameters: _Boolean_, _Int_, _Float_, _String_, _GameObject_ and _Custom_.

### GameObject
For this type of parameter, the **default value** cannot be set. It will always be **null** as default.

### Custom
Custom parameters refer to every other possible type: Quaternions, Vector3, Vector2, or a class type you made on your own. For this to work, **when you receive the parameter you have to cast it to whatever type it is**. In the section "LINK" you will find examples on how to receive this parameter type.

For this type of parameter, the **default value** cannot be set. It will always be **null** as default.

## Add Parameter

Adding a Parameter is as simple as it is to add an event. Just unfold your event settings, and press the "+Parameter" button.

[[https://github.com/kgazcurra/EventManagerWiki/blob/master/EventManager_AddParam.gif|alt=Adding Parameters]]

## Remove Parameter

To remove a Parameter, you have to first unfold the Event, unfold the "Parameters" and press the "-" button at the right side of the Parameter's name you want to remove.

[[https://github.com/kgazcurra/EventManagerWiki/blob/master/EventManager_RemoveParam.gif|alt=Removing Parameters]]