Problem: Repeated searching through arrays to find specific objects.
Solution: `Physics.query`

Queries are test functions that can be run on an object to see if it matches a specific format. Query functions are created with the [Physics.query](http://wellcaffeinated.net/PhysicsJS/docs/#Physics-query) helper which follows mongodb-like syntax.

Example:

```javascript
var wheelsArray = [];

var queryFn = Physics.query({
    name: 'circle', // only circles
    $nin: wheelsArray, // not in the wheelsArray
    labels: { $in: [ 'player', 'monster' ] } // that have player OR monster labels
});

var obj = {
    name: 'circle',
    labels: [ 'round' ]
};

queryFn( obj ); // -> false
// give it a player tag
obj.labels.push('player');
queryFn( obj ); // -> true
// put it inside the wheelsArray
wheelsArray.push( obj );
queryFn( obj ); // -> false
```