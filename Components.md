A component is a collection of properties (state) and methods (behaviors) attached to a game entity.  Any property attached to an entity that does not start with a dollar sign or underscore is a component.  A component prototype (or class constructor) can be registered with ngEcs engine or added ad-hoc to entities.  A component is attached to an entity either during creation or later using the $add method.

## Unregistered components using bare objects.

Unregistered components can be added during entity construction by passing an object literal to the entity constructor.

```
var e = ngEcs.$e({
  position: {x:0, y:0}
});

assert(e.position.x === 0);
```

Or added later using the $add method.

```
var e = ngEcs.$e();
e.$add('position', {x:0,y:0});

assert(e.position.x === 0);
```

They can be removed in a similar manner:

```
var e = ngEcs.$e();
e.$remove('position');

assert(typeof e.position === undefined);
```

## Unregistered components using a JavaScript class (discoraged)

Components can also be class instances instantiated using a constructor function.

```
function Vector(x,y) {
  this.x = x || 0;
  this.y = y || 0;
}

Vector.prototype.length = function() {
  return Math.sqrt(this.x*this.x + this.y*this.y);
}

var e = ngEcs.$e({
  position: new Vector(1,2);
});

assert(e.position.x === 1);
assert(e.position instanceof Vector);
```

Note that this method is discouraged as it makes it difficult to serialize entities.

## Registered components using a prototype object:

A component can be registered using just an object prototype.

```
ngEcs.$c('position', { 
  x: 0,
  y: 0,
  length: function() { /*.. */ }
});

var e = ngEcs.$e(['position']);

assert(e.position.x === 0);
```

Note that the object in the `$c` call is prototype of the newly-created component.  The resulting `position` component will be a new object with the registered prototype.  This is equivalent to:

```
ngEcs.$e({
  position: Object.create({ 
    x: 0,
    y: 0,
    length: function() { /*.. */ }
  });
});
```

To set values for a component registered in this way pass a state object to the constructor.  The component will be extended with state properties.

```
var e = ngEcs.$e({
  position: {x:1, y:2}
});

assert(e.position.x = 1);
```

This is equivalent to:

```
ngEcs.$e({
  position: angular.extend(Object.create({ x: 0, y: 0 }), {x:1, y:2});
});
```

## Registered components using a class constructor

Any class constructor can be registered as a component.  The same constructor can be registered as different components.

```
ngEcs.$c('position', Vector);
ngEcs.$c('velocity', Vector);
```

Then added to an entity with:

```
ngEcs.$e(['position','velocity']]);
```

or

```
ngEcs.$e({
  position: {x:1, y:2},
  velocity: {x:3, y:5},
});
```

Note that in this way the Vector constructor is called without any parameters (in this example `new Vector()`).  The second example above is equivalent to:

```
ngEcs.$e({
  position: angular.extend(new Vector(), {x: 1, y: 2}),
  velocity: angular.extend(new Vector(), {x: 3, y: 5}),
});
```

## Registered components using a class constructor with $inject

To inject values to the class constructor attach a $inject property to the constructor function.

```
// Vector constructor as defined as above

Vector.$inject = ['x','y'];

var e = ngEcs.$e({
  position: {x: 1, y: 2, z: 3}
});

assert(e.position.x === 1);
assert(typeof e.position.z === 'undefined');
assert(e.position instanceof Vector);
```

Note that in this case the constructor is responsible for registering the component properties.  This method si great for turning 3rd party object constructors into ngEcs components.