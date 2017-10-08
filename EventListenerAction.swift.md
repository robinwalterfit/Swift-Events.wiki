# EventListenerAction.swift

The `EventListenerAction.swift` inherits the EventListenerAction class.

You won't use this class, because it is used internally to store the actions to perform, when an event is triggered.

The EventListenerAction object stores whether an action can take a single parameter as `Any?`, whether it takes multiple parameters as `Any...` or it doesn't take any parameters at all. It stores also the priority of the callback.
**Note**: When an action takes multiple parameters they are given to the callback as `Array< Any >`!