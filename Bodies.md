**Bodies follow the [Factory Pattern](Fundamentals#the-factory-pattern).** Please read about the factory pattern to learn about **creation**, **declaration**, and **extending** bodies.

Bodies are the "what" of a physics simulation. They represent physical objects that can be rendered as DOM Elements, or drawn on canvas, or however you’d like to display them. They are not by default tied to any particular "view" or visual representation.

Bodies, like `point`, `circle`, or `convex-polygon`, are available as extensions.

Creating a body is done using the `Physics.body()` [factory function](Fundamentals#the-factory-pattern).

# Geometry

Bodies themselves don't oversee calculations about the shape. Instead all bodies have a `geometry` that represents a shape in local coordinates. This way, different body types may easily share geometries. The geometry for a body can be accessed via the `.geometry` variable.

**Geometries also follow the [Factory Pattern](Fundamentals#the-factory-pattern)**.

# Configuration options

Configuration options and their defaults for all bodies are:

```
// the x-coordinate
x: 0,
// the y-coordinate
y: 0,
// the x velocity
vx: 0,
// the y velocity
vy: 0,
// the initial rotation
angle: 0,
// the initial angular velocity
angularVelocity: 0,
// is the body fixed and imovable?
fixed: false,
// body mass
mass: 1.0,
// body restitution. How "bouncy" is it?
restitution: 1.0,
// what is its coefficient of friction with another surface with COF = 1?
cof: 0.8,
// what is the view object (mixed) that should be used when rendering? (see Renderers)
view: null
```

# Properties

Bodies have several properties that govern their behavior and interactions. These can be set via the configuration options upon calling the factory function, or they can be set on the body instance itself.

The information regarding **position**, **velocity**, and **acceleration** (linear and angular) are stored in a `.state` property. The `.state` variables of a body can be modified directly.

The following is an excerpt from the [body source code](https://github.com/wellcaffeinated/PhysicsJS/blob/master/src/core/body.js). It reveals the state properties available.

```javascript
this.state = {
    pos: vector( options.x, options.y ),
    vel: vector( options.vx, options.vy ),
    acc: vector(),
    angular: {
        pos: options.angle || 0.0,
        vel: options.angularVelocity || 0.0,
        acc: 0.0
    },
    old: {
        pos: vector(),
        vel: vector(),
        acc: vector(),
        angular: {
            pos: 0.0,
            vel: 0.0,
            acc: 0.0
        }
    }
};
```

The `.state.old` object holds the state variables from the previous integration step.

# Recalculating

Modification of some body properties might cause a need for the body to recalculate its data. This will depend on the body. Generally this is necessary for any modifications to the **geometry or mass** after creation.

Example:

```javascript
ball.mass = 2; // changed mass...
ball.recalc();
```

# Points

Points are equivalent to the base type, and all other bodies naturally extend from them. Other bodies will include the same configuration options and methods unless otherwise specified.

# Circles

In addition to the options included with the base type, circles also have a "radius" property.

```
// radius of the circle
radius: 1.0
```

# Convex Polygons

In addition to the options included with the base type, convex polygons also have a "vertices" property.

```
// array of points describing the hull. Clockwise or Counterclockwise
vertices: null
```

The vertices parameter is passed straight to the polygon geometry factory. It should be an array of vector-like values that represent the vertices of the polygon. The vertices can be defined with respect to whatever origin you like, because once they are passed they are converted to the center-of-mass frame (IE: all vertices will be automatically defined with respect to the center of mass).

Here is an example of the declaration of a square:

```javascript
var square = Physics.body('convex-polygon', {
    // place the center of the square at (0, 0)
    x: 0,
    y: 0,
    vertices: [
        { x: 0, y: 0 },
        { x: 0, y: 20 },
        { x: 20, y: 20 },
        { x: 20, y: 0 }
    ]
});
```
