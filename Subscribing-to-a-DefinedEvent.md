In this tutorial, we're going to subscribe to the event "MyEvent" defined here:

[[https://github.com/kgazcurra/EventManagerWiki/blob/master/ConfigWindow_Parameters.PNG|alt=Parameters]]

First, we need to import the namespace:

```c#
using KennethDevelops.Events;
```

To subscribe to this event, we simply type:

```c#
void Start(){
    EventManager.SubscribeToDefinedEvent("MyDefinedEvent", OnMyDefinedEvent);
}

private void OnMyDefinedEvent(DefinedEvent definedEvent){

}
```

As we can see, we called the method **SubscribeToDefinedEvent** of the static class EventManager, passed the **eventId** and then the method that will be executed when our event is triggered.

Pay attention to the method. It is important that we **return nothing** (void) and we receive a **DefinedEvent** object, because that is how we get all the parameters sent to us.


## Parameters

To get the parameters from the recently thrown event, depending on the type:

### Boolean

```c#
var myParam = definedEvent.GetBoolParameter("myParameterName");
```

### Int

```c#
var myParam = definedEvent.GetIntParameter("myParameterName");
```

### Float

```c#
var myParam = definedEvent.GetFloatParameter("myParameterName");
```

### String

```c#
var myParam = definedEvent.GetStringParameter("myParameterName");
```

### GameObject

```c#
var myParam = definedEvent.GetGameObjectParameter("myParameterName");
```

### Custom

```c#
var myParam = definedEvent.GetCustomParameter("myParameterName");
```