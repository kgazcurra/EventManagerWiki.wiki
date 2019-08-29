After the condition is triggered, TriggerDispatcher checks if the collider meets the
requirements for the specified filters, either a layer, tag or name contains filter.

[[https://github.com/kgazcurra/EventManagerWiki/blob/master/TriggerDispatcher_Filters.PNG|alt=TriggerDispatcher Filters]]

## Layer Filter

Provides a LayerMask to filter every collider that goes through the initially defined
condition. You need to check every layer that you want to admit as valid. Default value is
**Everything** which means that every layer is considered valid.

[[https://github.com/kgazcurra/EventManagerWiki/blob/master/TriggerDispatcher_LayerFilter.PNG|alt=TriggerDispatcher Layer Filter]]

## Tag Filter

You can filter colliders by tag too. The action will perform if the collider has any of the
defined tags.You can add as many as you want by pressing the “+Tag” button and then
removed then with the trash button on the far right.

[[https://github.com/kgazcurra/EventManagerWiki/blob/master/TriggerDispatcher_TagFilter1.PNG|alt=TriggerDispatcher Tag Filter]]

[[https://github.com/kgazcurra/EventManagerWiki/blob/master/TriggerDispatcher_TagFilter2.PNG|alt=TriggerDispatcher Tag Filter]]

## Name Filter

Finally, you can also filter colliders name. This filter will make the collision valid and
perform the action if **any** of the defined strings are contained within the name of the
collider’s gameobject. This means that, if the collider’s name is “Player Two” and your
filter has the string “Player” defined, it will be valid because the name contains the
defined string.
You can add as many as you want by pressing the “+String” button and then removed
then with the trash button on the far right.

[[https://github.com/kgazcurra/EventManagerWiki/blob/master/TriggerDispatcher_NameFilter.PNG|alt=TriggerDispatcher Name Filter]]


## See Also

* [TriggerDispatcher](https://github.com/kgazcurra/EventManagerWiki/wiki/TriggerDispatcher)
* [Conditions](https://github.com/kgazcurra/EventManagerWiki/wiki/Conditions)
* [Actions](https://github.com/kgazcurra/EventManagerWiki/wiki/Actions)

* [Config Window](https://github.com/kgazcurra/EventManagerWiki/wiki/Configuration-Window)
* [Events](https://github.com/kgazcurra/EventManagerWiki/wiki/Events)
* [Parameters](https://github.com/kgazcurra/EventManagerWiki/wiki/Parameters)