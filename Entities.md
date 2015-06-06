An Entity is bag of game properties and behaviors (components). By convention properties that do not start with a $ or _ are considered components.

## Creating entities

A new entity can be created and added to the game engine by calling the `ngEcs.$e()` method.  Without any of parameters a new entity will be created with a random id.

```
var e = ngEcs.$e();

assert(typeof e._id === 'string');
assert(e instanceof Entity);
```

Optionally an entity id may be provided as teh first parameter:

```
var e = ngEcs.$e('thePlayer');

assert(e._id === 'thePlayer');
```

To add components a state object can be provided (if an id is specified the state object is the second parameter).

```
var e = ngEcs.$e({
  position: {x:0, y:0}
});

assert(e.position.x === 0);
```

Any key that is a registered component will be created using the registered component constructor (See [Components](../Components)).  An entity can also be created by providing an array of registered component names.

```
var e = ngEcs.$e(['position']);

assert(e.position.x === 0);
```

## Adding and removing components

A component can be added to an existing entity using the $add method.

```
var e = ngEcs.$e();
e.$add('position', {x:0,y:0});

assert(e.position.x === 0);
```

And removed in a similar manner:

```
var e = ngEcs.$e();
e.$remove('position');

assert(typeof e.position === undefined);
```

## Selecting entities by id

Entities add to the engine can be accessed by id either in the `entities` property of the game engine or using the `$entities` service.

```
var thePlayer = ngEcs.entities.thePlayer;
assert(thePlayer  === $entities.thePlayer);
```

## Selecting entities by family

A family of entities can be selected by providing an array of compoenent keys:

```
var moving = ngEcs.$f(['position','velocity');
```

See [Families](../Families).