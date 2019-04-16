In this tutorial, we're going to trigger the event **"MyEvent"** defined here:

[[https://github.com/kgazcurra/EventManagerWiki/blob/master/ConfigWindow_Parameters.PNG|alt=Parameters]]

To trigger this event we simply type:

```c#
new DefinedEvent("MyEvent").Trigger();
```

As easy as that.

You can see that **we're not sending any parameters** here, and that our event actually has 3. This means that every subscriber of this event will receive all these parameters with their default value.

To properly set the parameters' values, we simply type:

```c#
new DefinedEvent("MyEvent").SetBoolParameter("BoolParam", true)
                           .SetIntParameter("IntParam", 15)
                           .SetStringParameter("StringParam", "test value")
                           .Trigger();
```

As we see above, we set the 3 parameters of type Bool, Int and String, but we also have Float, GameObject and Custom types. To set those, we can use the following methods:

* Float:
```c#
new DefinedEvent("MyEvent").SetFloatParameter("FloatParam", 4f)
                           .Trigger();
```
* GameObject
```c#
new DefinedEvent("MyEvent").SetGameObjectParameter("GameObjectParam", gameObject)
                           .Trigger();
```
* Custom
```c#
new DefinedEvent("MyEvent").SetCustomParameter("CustomParam", new Quaternion())
                           .Trigger();
```

## Test

Test