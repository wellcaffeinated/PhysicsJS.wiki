**Bodies follow the [Factory Pattern](Fundamentals#the-factory-pattern).** Please read about the factory pattern to learn about **creation**, **declaration**, and **extending** bodies.

The body subtypes included with the PhysicsJS library are: `point`, `circle`, and `convex-polygon`.

## Points

Points are the base type, and all other bodies naturally extend from them. Other bodies will include the same configuration options and methods unless otherwise specified.

### Configuration options

Point configuration options and their defaults are:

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

## Circles

In addition to the options included with the point type, circles also have a "radius" property.

```
// radius of the circle
radius: 1.0
```

## Convex Polygons

In addition to the options included with the point type, circles also have a "vertices" property.

```
// array of points describing the hull. Clockwise or Counterclockwise
vertices: null
```
