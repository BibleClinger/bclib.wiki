This class is meant to provide a main program loop, such as a game loop, with the ability to have other code receive updates from it.

The classic example would be the game loop. A game might require audio, keyboard and mouse input, graphics updates, and physics calculations. Each one of these features can be handled by an individual object. These objects can be passed to an instance of the Engine class for regular updating. The term we are using for these objects will be "interfaces." This instance will attempt to call the following functions on each interface, if they are defined:

- `init`: Called immediately when added to the Engine
- `tick`: Called each iteration of the loop
- `update`: Called each iteration of the loop, if there is no `tick` function defined
- `deinit`: Called upon exiting of the loop

These functions are all optional.

If you use `Engine.run`, then it blocks. You can avoid this and manually call `Engine.tick` yourself. In this case, you must call `Engine.deinit` yourself in order. Alternatively, you can add one Engine to another Engine as an interface.

The following is an example of how Engine can be used in conjunction with Timer:

```julia
import "bclib"

timeToWait = 5 // Time in seconds that we want the timer to run

onTimeout = function(timer)
    print "It's been " + timeToWait + " seconds!"
    engine.quit
end function

timer = bclib.Timer.Create(timeToWait, @onTimeout, true)
engine = bclib.Engine.Create(timer)

print "We wait " + timeToWait + " seconds..."
engine.run
print "Program over!"
```

Engine provides the ticking mechanism for the timer. Alternatively, you would need to set up your own manual way to tick the timer.

# API Summary

- Engine
    - Engine.Create
    - Engine.Make
    - Engine.add
    - Engine.remove
    - Engine.setContext
    - Engine.getContext
    - Engine.quit
    - Engine.run
- Interface
    - Interface: init
    - Interface: tick
    - Interface: deinit

Note: Interface is not a class, but an implementation for user objects to correspond to.

# Function Documentation

## Engine.Create

Engine.Create = function(interfaces = null, context = null)

Input:
- `interfaces`: This can be a list or a single instance, but each interface is expected to be either a funcRef or an object with a `tick` or `update` function. If it is neither, then it will simply waste CPU cycles being there.
- `context`: Any optional and arbitrary item that you want the Engine to have. This can be used to share game state data between interfaces, for example.

All map interfaces are examined for an `init` function. If it exists, it is called.

## Engine.Make

Alias for Engine.Create

## Engine.add(self, interfaces)

This function adds 

Input: 
- `interfaces`: This can be a list or a single instance, but each interface is expected to be either a funcRef or an object with a `tick` or `update` function. If it is neither, then it will simply waste CPU cycles being there.

All map interfaces are examined for an `init` function. If it exists, it is called.

## Engine.remove(self, interfaces)

Input: 
- `interfaces`: This can be a list or a single instance. If an interface is found in the Engine's list of interfaces, it is removed.

Removes an interface from the Engine instance after the current tick has expired and all interfaces have been ticked. This means that it is possible for one interface to attempt to remove another interface, and for that 2nd interface to receive a single tick before being removed. It also means that removal is safe to be done from inside an interface's tick function.

## Engine.deinit

It examines each map interface for a `deinit` entry, and if it is found, it is called.

Notes:
- `Engine.run` and `Engine.tick` should NOT be called after `Engine.deinit` is called.
- This function is only exposed for manual control if you are manually ticking the engine yourself, although this is not typically recommended.
- If an instance of Engine is passed in as an interface to another instance of Engine, then removal of the interface will trigger this function. This means you should not add and remove and add the same instance of Engine as an interface to another Engine.

## Engine.setContext(self, context)

Adds context to the Engine instance. It can be used to share game state data between interfaces.

Input:
- `context`: The data that you wish to share between interfaces

## Engine.getContext

Returns the context of the Engine instance.

## Engine.quit

This signals to the Engine that it should quit. This is how `Engine.run` knows when to stop.

## Engine.tick(self, delta)

This provides a tick to all interfaces with the delta value it has received.

Input:
- `delta`: The amount of time in seconds that has passed since the last frame.

Note: This is only exposed for manual ticking if you are manually controlling the instance, but it is not recommended.

## Engine.run

Runs the engine in a blocking loop. When `Engine.quit` is called, the loop condition will resolve to false. This means the loop will finish its current iteration, ticking all interfaces first. When the loop is exited, `Engine.deinit` is then called.

## Interface.init(self, engine)

Map interfaces may implement a `init` function with the function signature above. Interfaces may store the Engine instance for later access.

Input:

- `engine`: the instance of the engine that is calling `init`.

## Interface.tick(delta) or function(delta)

Map interfaces may implement a `tick` function with the function signature above. Although it is optional, there is usually no point in not implementing it.

funcRefs will be called with a single argument `delta`, and will not have access to the Engine instance unless provided via `globals` or `outers`.

Input:
- `delta`: The amount of time in seconds that has passed since the last frame.

## Interface.deinit

Map interfaces may implement a `deinit` function with the function signature above. If present, it will be called when either the interface is removed or else when `Engine.deinit` has been called.