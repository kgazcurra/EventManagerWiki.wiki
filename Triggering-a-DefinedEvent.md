In this tutorial, we're going to trigger the event **"MyEvent"** defined here:

[[https://github.com/kgazcurra/EventManagerWiki/blob/master/ConfigWindow_Parameters.PNG|alt=Parameters]]

Now, there are various ways of trigger a DefinedEvent. We're going for the easiest first:

```c#
new DefinedEvent("MyEvent").Trigger();
```

And that's all.

Test

## Test

Test