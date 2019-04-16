In this tutorial, we're going to trigger the event **"MyEvent"** defined here:

[[https://github.com/kgazcurra/EventManagerWiki/blob/master/ConfigWindow_Parameters.PNG|alt=Parameters]]

Now, to trigger this event we simply type:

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

Test

## Test

Test