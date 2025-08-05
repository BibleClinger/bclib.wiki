# Purpose

For keeping track of time and executing code when a certain amount of time is up.

Instances of Timer need to be ticked by an external source. One way to do this without rolling out the loop yourself is to use [Engine](Engine). This is an example:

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

# API Summary

- Timer:
    - Timer.Create(seconds, callback, start=false, loop=false, context=null)
    - Timer.start
    - Timer.pause
    - Timer.stop(self, newTime)
    - Timer.setLoop(self, loop)
    - Timer.getLoop
    - Timer.reset(self, newTime)
    - Timer.isActive
    - Timer.setData(self, data)
    - Timer.getData
    - Timer.tick(self, delta)
    - Timer.update(self, delta)
- Callback:
    - Callback.onTimer(self, timer) or Callback(timer)

Note: Callback is not a class but an implementation for user objects to correspond to.

# Detailed Documentation

## Timer.Create(seconds, callback, start=false, loop=false, data=null)

This function creates a timer object. This object must be ticked by an external source. See Timer.Tick.

Input:

- `seconds`: The time in seconds before the timer should alert.
- `callback`: The callback object or function for when the timer has alerted. If `callback` is a function, then it is called directly with the timer being passed as the argument. If `callback` is a map, then the function checks if it can safely invoke `callback.onTimeout(self)` before doing so.
- `start`: If true, marks the timer as started immediately. Note: The timer must be active/started or else ticking it does nothing. See `Timer.start`. Default: false.
- `loop`: If true, will start the timer over after it alerts, and will alert again. Default: false
- `context`: Arbitrary data that the timer should hold, perhaps for reference. Retrievable via `Timer.getContext`.

## Timer.start

Marks the timer as active. Timer.tick will cause the timer object to count time. This must be called to start a timer, and it must be called to resume a timer after it has been paused.

## Timer.pause

Marks the timer as inactive. Timer.tick will have no effect.

## Timer.stop(self, newTime)

The timer is made inactive, and its internal count reset. This is equivalent to calling `Timer.pause` and then `Timer.reset`.

Input:
- `newTime`: The time in seconds before the timer should alert the next time. Default: null

Returns true if `newTime` was accepted, and false if it was not.

## Timer.setLoop(self, loop=true)

Sets whether the timer should loop or not.

Input:
`loop`: true or false. This can be a "truthy" value, since it is tested against `true`.

## Timer.getLoop

Returns true if the timer is set to loop, and false otherwise.

## Timer.reset(self, newTime)

Resets the internal count of the timer. This does not change whether the timer is active or not.

Input:
- `newTime`: The time in seconds before the timer should alert the next time. Default: null

Returns true if `newTime` was accepted, and false if it was not.

## Timer.isActive

Return: true, if the timer is still active; false if not.

## Timer.setContext(self, context)

Sets the arbitrary context stored in the Timer object.

Input:
- `context`: the arbitrary context that is stored in the Timer object

## Timer.getContext

Retrieves the arbitrary context stored in the Timer object.

## Timer.tick(self, delta)

Ticks the timer along if and only if the timer is active. See Timer.Create, Timer.start and Timer.isActive.

Input:

- `delta`: The amount of time that passed since the last tick.

## Timer.update

Alias for Timer.tick

## Timer.timeLeft

Amount of time left in seconds before the timer should alert.

Note: receiving a value from this function does not mean that the timer is active.

## Timer.timeTotal

Amount of time in seconds that this timer was set to alert.

## Callback.onTimer(self, timer) or Callback(timer)

The timer calls a callback when the timer has expired. The callback can be either a map with an `onTimer` function, or else it can be a direct funcRef. In either case, the timer itself is passed as an argument.

Input:
`timer`: The timer that alerted and is calling this callback.

Note: See `Timer.getContext` and `Timer.setContext` for ways of sharing data between the callback and other parts of code.