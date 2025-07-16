This class represents a state machine. It can be used small-scale within a program, or it can be used to run the bulk of the program's code. Within this class is another class called State. It can be instanced via `Machine.State`.

An instance of Machine can be thought of as composing essentially the following (with some additional details):

- A collection of states
- A collection of events
- A collection of transitions

There is one state active at a given time. When the state is first entered, the machine attempts to called `enter` on the state instance if it exists. Afterwards, if the machine itself is being ticked, then the machine attempts to call `tick` every cycle if it exists, or if it does not exist, then it tries to call `update` every tick if it exists. When a state transition has been invoked, the machine attempts to call `exit` on the state it is leaving, if it exists.

This class can be somewhat versatile with different styles. Consider the following example:

```julia
import "bclib"

CYCLES = 5

green = bclib.Machine.State("GREEN").on("LIGHTCHANGE", "YELLOW")
yellow = bclib.Machine.State("YELLOW").on("LIGHTCHANGE", "RED")
red = bclib.Machine.State("RED").on("LIGHTCHANGE", "GREEN")

green.enter = function(self)
    print "GREEN: Traffic can go."
end function

yellow.enter = function(self)
    print "YELLOW: Traffic should stop if possible."
end function

red.enter = function(self)
    print "RED: Traffic must stop!"
end function

states = [green, yellow, red]
trafficLight = bclib.Machine.Create(states, "GREEN")

print "Running a traffic light for " + CYCLES + " light changes: "
print

trafficLight.start
for i in range(1, CYCLES-1)
    wait 1
    trafficLight.raiseEvent "LIGHTCHANGE"
end for

print
print "We are done with the traffic light simulation."
```

This is an example where the state machine responds to events raised externally, and doesn't need to be ticked.

## API Documentation

TODO