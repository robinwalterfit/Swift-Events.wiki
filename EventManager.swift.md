# EventManager.swift

On this page you can read about all `func`s of the EventManager and how to use them.

***

The `EventManager` object holds two variables.

The first variable `listeners` is of type `Dictionary< String, NSMutableArray >`. `listeners` stores all the events identified by a `String`. The callbacks are internally converted to an `EventListenerAction` object and are stored as `NSMutableArray`.

The second variable `done` is of type `Array< String >` and stores the names of the triggered events.

Both variables are only available for the object itself.

***

The `EventManager` object has some useful methods.

The initializer method of the object is just used to initialize the variables.

The first `func` is `addListener`. This method takes 3 parameters. The first parameter `tag: String` takes the name of the event. The second parameter `action: @escaping ( () -> () )` takes a `closure` or a method reference for the callback when the event is triggered. The third parameter `priority: UInt8 = 10` declares the priority of the callback. It has a default value of 10. The `addListener` method has some overloads. It is possible that the callback for the `action` parameter can take no parameters (`() -> ()`), an optional parameter (`( Any? ) -> ()`) or multiple parameters (`( Any... ) -> ()`). `addListener` returns an `Int`. This `Int` represents the index of the callback stored in the `NSMutableArray`.

The next method can make use of the `Int` that was returned by `addListener`. The `removeListener` method can remove all callbacks for an entire event or remove a single callback with the `index`. The first parameter `tag: String` takes the name of the event, the second parameter is optional and declared as `index: Int? = nil`. If the index is `nil`, `removeListener` will remove the entire event, else it will remove a single callback. **Note** that this method works only, when the event wasn't triggered. You can check this with `isDone`.

The method `clearManager` takes no parameters and removes all events with their callbacks.

If you want to fire an event you have to call the `trigger` method. This method takes two parameters. The first parameter `tag: String` takes the name of the event, that should fire. The second parameter `param: Any?` is optional. If there is a single parameter other than `nil`, this parameter will be given to the callback. There is also an overload. The overload can take multiple parameters `param: Any...`. These parameters will be given to the callback as an array. When an event was triggered it will be removed from the `listeners Dictionary` and added to the `done Array`.

To check whether a specific event was already fired, use the `isDone` method. This method takes a single parameter `tag: String` and returns a `Bool`. If the event is in the `done Array`, it will return true, else it will return false.

The last method is the `internal func sort`. It is used to sort the callbacks by their priority. You can find the currently used quicksort algorithm [here](https://gist.github.com/robinwalterfit/60a42c388d35b66cba7cf7864bc0fb98).