In a few words, TriggerDispatcher is a new feature that helps us easily perform certain
actions when an object collides with it or enter its trigger area, without needing a single
line of code.

[[https://github.com/kgazcurra/EventManagerWiki/blob/master/TriggerDispatcher_1.PNG|alt=TriggerDispatcher Inspector]]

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
