This class is meant to provide a main program loop, such as a game loop, with the ability to have other code receive updates from it.

The classic example would be the game loop. A game might require audio, keyboard and mouse input, graphics updates, and physics calculations. Each one of these features can be handled by an individual object. These objects can be passed to an instance of the Engine class for regular updating. The term we are using for these objects will be "interfaces." This instance will attempt to call the following functions on each interface, if they are defined:

- `init`: Called immediately when added to the Engine
- `tick`: Called each iteration of the loop
- `update`: Called each iteration of the loop, if there is no `tick` function defined
- `deinit`: Called upon exiting of the loop

These functions are all optional.

This can also be used to provide automated ticking without needing to set up your own loop. If you use Timer, for example, it will need to be ticked by some external source. Engine can fulfill this requirement.

```julia
import "bclib"

timeToWait = 5

onTimeout = function(timer)
    print "It's been " + timeToWait + " seconds!"
    engine = timer.getContext
    engine.quit
end function

engine = bclib.Engine.Create
timer = bclib.Timer.Create(timeToWait, @onTimeout, true, false, engine)
engine.add timer

print "We wait " + timeToWait + " seconds..."
engine.run
print "Program over!"
```

Engine provides the ticking mechanism for the timer. Alternatively, you would need to set up your own manual way to tick the timer.

# API Summary

- Engine.Create
- Engine.Make
- Engine.add
- Engine.remove
- Engine.setContext
- Engine.getContext
- Engine.quit
- Engine.run

# Function Documentation

TODO