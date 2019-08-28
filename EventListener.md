The Event Listener is a component that allows you to subscribe to an event and trigger one or more actions without the need to code.

[[https://github.com/kgazcurra/EventManagerWiki/blob/master/EventListener.png|alt=Event Listener]]

To use it, we can simply select a GameObject, press the "Add component" button and add the "EventListener" component. Now that we are there, we can see that it asks us to configure the [Event](https://github.com/kgazcurra/EventManagerWiki/wiki/Events) to which it will be subscribed to and the actions that it will be performing when the defined event gets triggered.

Also, you can set the **priority** of this listener, this way you can ensure that your configured actions will be executed before (or after) other methods subscribed to that same event. Default value is always 100.

We can add an action and pass the object that has the method we want to execute (or the property we want to modify) and then we select said method or property.

[[https://github.com/kgazcurra/EventManagerWiki/blob/master/EventListener.gif|alt=Event Listener]]