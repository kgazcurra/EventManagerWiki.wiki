In this tutorial, we're going to subscribe to the event "MyEvent" defined here:

[[https://github.com/kgazcurra/EventManagerWiki/blob/master/ConfigWindow_Parameters.PNG|alt=Parameters]]

First, we need to import the namespace:

```c#
using KennethDevelops.Events;
```

To subscribe to this event, we simply type:

```c#
void Start(){
    EventManager.SubscribeToEvent("MyEvent", OnMyEvent);
}

private void OnMyEvent(DefinedEvent definedEvent){

}
```

As we can see, we called the method **SubscribeToEvent** of the static class EventManager, passed the **eventId** and then the method that will be executed when our event is triggered.

Pay attention to the method. It is important that we **return nothing** (void) and we receive a **DefinedEvent** object, because that is how we get all the [Parameters](https://github.com/kgazcurra/EventManagerWiki/wiki/Parameters) that were sent to us.


## Parameters

To get the [Parameters](https://github.com/kgazcurra/EventManagerWiki/wiki/Parameters) from the recently thrown event, depending on the type:

### Boolean

```c#
bool myParam = definedEvent.GetBoolParameter("myParameterName");
```

### Int

```c#
int myParam = definedEvent.GetIntParameter("myParameterName");
```

### Float

```c#
float myParam = definedEvent.GetFloatParameter("myParameterName");
```

### String

```c#
string myParam = definedEvent.GetStringParameter("myParameterName");
```

### GameObject

```c#
GameObject myParam = definedEvent.GetGameObjectParameter("myParameterName");
```

### Custom

We have two ways of getting a Custom [Parameter](https://github.com/kgazcurra/EventManagerWiki/wiki/Parameters). The first, to get it as an _object_:

```c#
object myParam = definedEvent.GetCustomParameter("myParameterName");
```

Or to specify the type:

```c#
T myParam = definedEvent.GetCustomParameter<T>("myParameterName");
```

In the example above, T is the type of our [Parameter](https://github.com/kgazcurra/EventManagerWiki/wiki/Parameters). Let's see another example, this time with a _Quaternion_ type:

```c#
Quaternion myParam = definedEvent.GetCustomParameter<Quaternion>("myParameterName");
```

## Unsubscribe to DefinedEvent

To unsubscribe to a DefinedEvent, you simply type:

```c#
EventManager.UnsubscribeToEvent("eventId", OnEvent);
```

The first string being the **event's ID** or event's name, and the second being the **Callback** (the method that you previously subscribed to this event).

For the example case we gave at the beginning of this page, it would be:

```c#
EventManager.UnsubscribeToEvent("MyEvent", OnMyEvent);
```