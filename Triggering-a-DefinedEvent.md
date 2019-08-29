In this tutorial, we're going to trigger the event **"MyEvent"** defined here:

[[https://github.com/kgazcurra/EventManagerWiki/blob/master/ConfigWindow_Parameters.PNG|alt=Parameters]]

First, we need to import the namespace:

```c#
using KennethDevelops.Events;
```

And now, to trigger this event we simply type:

```c#
new DefinedEvent("MyEvent").Trigger();
```

As easy as that.

You can see that **we're not sending any [Parameters](https://github.com/kgazcurra/EventManagerWiki/wiki/Parameters)** here, and that our event actually has 3. This means that every subscriber of this event will receive all these [Parameters](https://github.com/kgazcurra/EventManagerWiki/wiki/Parameters) with their **default value**.

To properly set the [Parameters](https://github.com/kgazcurra/EventManagerWiki/wiki/Parameters)' values, we simply type:

```c#
new DefinedEvent("MyEvent").SetBoolParameter("BoolParam", true)
                           .SetIntParameter("IntParam", 15)
                           .SetStringParameter("StringParam", "test value")
                           .Trigger();
```

As we see above, we set the 3 [Parameters](https://github.com/kgazcurra/EventManagerWiki/wiki/Parameters) of type **Bool**, **Int** and **String**, but we also have **Float**, **GameObject** and **Custom** types. To set those, we can use the following methods:

### Float:
```c#
new DefinedEvent("MyEvent").SetFloatParameter("FloatParam", 4f)
                           .Trigger();
```
### GameObject
```c#
new DefinedEvent("MyEvent").SetGameObjectParameter("GameObjectParam", gameObject)
                           .Trigger();
```
### Custom
```c#
new DefinedEvent("MyEvent").SetCustomParameter("CustomParam", new Quaternion())
                           .Trigger();
```

## See Also

* [Configuration](https://github.com/kgazcurra/EventManagerWiki/wiki/Configuration)
* [Parameters](https://github.com/kgazcurra/EventManagerWiki/wiki/Parameters)