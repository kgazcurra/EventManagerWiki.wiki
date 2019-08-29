TriggerDispatcher will perform a series of actions defined by you when the condition is
met and the filters are passed through. You can add an action with the “+Action” button
and remove them with the trash button on the far right. You can also reorder them with
the arrow buttons. Remember, execution order is important as it represents what actions
will be performed first.
There are currently 3 types of actions: _Trigger Event_, _Execute Method_ and _Wait_.

[[https://github.com/kgazcurra/EventManagerWiki/blob/master/TriggerDispatcher_NameFilter.PNG|alt=Wait Action]]

## Wait

This is the simplest action of them all. This will get the TriggerDispatcher on hold for the
specified time and continue executing the following actions after the wait.

[[https://github.com/kgazcurra/EventManagerWiki/blob/master/TriggerDispatcher_Wait.PNG|alt=Wait Action]]

## Trigger Event

As the name of the action says, this triggers an event (previously defined in Event
Manager’s Config Window).

[[https://github.com/kgazcurra/EventManagerWiki/blob/master/TriggerDispatcher_TriggerEvent.PNG|alt=Wait Action]]

You can then choose what Event to Trigger and the delay, meaning how much time (in
seconds) to wait to trigger this event. Important Note: if an action is configured to trigger
an event with delay, the following actions (if any) will still perform immediately instead of
waiting for the event to trigger. If you want following actions to wait for the event to
trigger, you should add a **Wait** action before and keep the delay value to 0.

If the event you chose has parameters, you can configure what values you want to be
sent:

[[https://github.com/kgazcurra/EventManagerWiki/blob/master/TriggerDispatcher_TriggerEvent2.PNG|alt=Wait Action]]

Please note that besides Custom parameters, every other parameter value can be set
(bool, int, float, string, Vector2, Vector3 and GameObject)

## Execute Method

Similar to EventListener, this action will execute a series of custom methods defined by
you.

[[https://github.com/kgazcurra/EventManagerWiki/blob/master/TriggerDispatcher_ExecuteMethod1.PNG|alt=Execute Method]]

You can add an action and pass the object that has the method we want to execute (or
the property we want to modify) and then we select said method or property.

[[https://github.com/kgazcurra/EventManagerWiki/blob/master/TriggerDispatcher_ExecuteMethod2.PNG|alt=Execute Method]]

Finally, if the method requires a parameter to be sent as argument (or if you selected a
property), you can set the value in the field below the method/property field.

[[https://github.com/kgazcurra/EventManagerWiki/blob/master/TriggerDispatcher_ExecuteMethod3.PNG|alt=Execute Method]]

[[https://github.com/kgazcurra/EventManagerWiki/blob/master/TriggerDispatcher_ExecuteMethod4.PNG|alt=Execute Method]]


## See Also

* [TriggerDispatcher](https://github.com/kgazcurra/EventManagerWiki/wiki/TriggerDispatcher)
* [Conditions](https://github.com/kgazcurra/EventManagerWiki/wiki/Conditions)
* [Filters](https://github.com/kgazcurra/EventManagerWiki/wiki/Filters)

* [Config Window](https://github.com/kgazcurra/EventManagerWiki/wiki/Configuration-Window)
* [Events](https://github.com/kgazcurra/EventManagerWiki/wiki/Events)
* [Parameters](https://github.com/kgazcurra/EventManagerWiki/wiki/Parameters)

