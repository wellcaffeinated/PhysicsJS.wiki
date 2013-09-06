**Behaviors follow the [Factory Pattern](Fundamentals#the-factory-pattern).** Please read about the factory pattern to learn about **creation**, **declaration**, and **extending** behaviors.

**Note**: Because some english speaking countries (like Canada and the Great Britain)
spell the word with a "u" (behaviour), an alias has been created so that
**`.behavior()`** and **`.behaviour()`** are both valid.

Behaviors (or Behaviours) are the "how" of a physics simulation. They are rules applied
to the world that act on bodies during every timestep to simulate specific physical laws.
A world without any behaviors will act as an infinite, frictionless vacuum.
(No behaviors are included in the core library, they are available as extensions)

The most familiar example of a behavior is adding "**gravity**" to a simulation. What is most often
meant by "gravity" is a constant acceleration in the downward (positive "y") direction.
Because of the frequent need for this, a "constant-acceleration" behavior is available
as an extension.

Example:

```javascript
// add some gravity
var gravity = Physics.behavior('constant-acceleration', {
    acc: { x : 0, y: 0.0004 } // this is the default
});
world.add( gravity );
// later... flip the world upside down!
gravity.setAcceleration({ x: 0, y: -0.0004 });
```

Some behaviors act as "detectors", which don't modify bodies directly. Instead
they detect specific events and announce them to the world's [pubsub](./PubSub)
system so other behaviors can take appropriate actions. One example of this is
[collision detection and response](./Collisions). There are separate behaviors 
for collision detection, collision response, and even so-called "sweep and prune"
optimization algorithms.

