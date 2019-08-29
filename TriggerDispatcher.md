In a few words, TriggerDispatcher is a new feature that helps us easily perform certain
actions when an object collides with it or enter its trigger area, without needing a single
line of code.

[[https://github.com/kgazcurra/EventManagerWiki/blob/master/TriggerDispatcher_FullScreen.PNG|alt=TriggerDispatcher Inspector]]

[[https://github.com/kgazcurra/EventManagerWiki/blob/master/TriggerDispatcher_1.PNG|alt=TriggerDispatcher Inspector]]
> A close up of the inspector window

## Conditions

The conditions of the TriggerDispatcher are simply when the action will be trigger, will it
be when it collided with an object? When an object entered its trigger area? When it exits
it? Etc.

[[https://github.com/kgazcurra/EventManagerWiki/blob/master/TriggerDispatcher_Conditions.PNG|alt=TriggerDispatcher Conditions]]

Available condition types are:
* OnTriggerEnter
* OnTriggerExit
* OnTriggerStay
* OnCollisionEnter
* OnCollisionExit
* OnCollisionStay

All of these conditions work for every type of Collider, 2D or 3D. As you can see, you can
add as many conditions as you’d like with the “+Condition” button and also remove with
the trash icon button at the far right.

## Filters

After the condition is triggered, TriggerDispatcher checks if the collider meets the
requirements for the specified filters, either a layer, tag or name contains filter.

[[https://github.com/kgazcurra/EventManagerWiki/blob/master/TriggerDispatcher_Filters.PNG|alt=TriggerDispatcher Filters]]

### Layer Filter

Provides a LayerMask to filter every collider that goes through the initially defined
condition. You need to check every layer that you want to admit as valid. Default value is
**Everything** which means that every layer is considered valid.

[[https://github.com/kgazcurra/EventManagerWiki/blob/master/TriggerDispatcher_LayerFilter.PNG|alt=TriggerDispatcher Layer Filter]]

### Tag Filter

You can filter colliders by tag too. The action will perform if the collider has any of the
defined tags.You can add as many as you want by pressing the “+Tag” button and then
removed then with the trash button on the far right.

[[https://github.com/kgazcurra/EventManagerWiki/blob/master/TriggerDispatcher_TagFilter1.PNG|alt=TriggerDispatcher Tag Filter]]

[[https://github.com/kgazcurra/EventManagerWiki/blob/master/TriggerDispatcher_TagFilter2.PNG|alt=TriggerDispatcher Tag Filter]]

### Name Filter

Finally, you can also filter colliders name. This filter will make the collision valid and
perform the action if **any** of the defined strings are contained within the name of the
collider’s gameobject. This means that, if the collider’s name is “Player Two” and your
filter has the string “Player” defined, it will be valid because the name contains the
defined string.
You can add as many as you want by pressing the “+String” button and then removed
then with the trash button on the far right.

## Actions

TriggerDispatcher will perform a series of actions defined by you when the condition is
met and the filters are passed through. You can add an action with the “+Action” button
and remove them with the trash button on the far right. You can also reorder them with
the arrow buttons. Remember, execution order is important as it represents what actions
will be performed first.
There are currently 3 types of actions: _Trigger Event_, _Execute Method_ and _Wait_.

[[https://github.com/kgazcurra/EventManagerWiki/blob/master/TriggerDispatcher_NameFilter.PNG|alt=Wait Action]]

### Wait

This is the simplest action of them all. This will get the TriggerDispatcher on hold for the
specified time and continue executing the following actions after the wait.

[[https://github.com/kgazcurra/EventManagerWiki/blob/master/TriggerDispatcher_Wait.PNG|alt=Wait Action]]

### Trigger Event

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

### Execute Method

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

