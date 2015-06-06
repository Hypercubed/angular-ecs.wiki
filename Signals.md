Internally ngEcs uses [js-signals](https://millermedeiros.github.io/js-signals/) for events and messaging.  Signals are attached to the ngEcs engine, entities, and to entity families.

[Comparison between different Observer Pattern implementations](https://github.com/millermedeiros/js-signals/wiki/Comparison-between-different-Observer-Pattern-implementations)

## ngEcs

`ngEcs.started`  -- Dispatched when `ngEcs.start()` is called.

`ngEcs.stopped`  -- Dispatched when `ngEcs.stop()` is called.

`ngEcs.updated`  -- Dispatched when the update loop is triggered (for example `ngEcs.$update()` or during the game loop).

`ngEcs.rendered`  -- Dispatched when the render loop is triggered (for example `ngEcs.render()` or during the game loop).

## instanceof Entity

`e.$componentAdded` -- Dispatched when an component is added to an entity (for example `entity.$add()`).

`e.$componentRemoved` -- Dispatched when an component is added to an entity (for example `entity.$remove()`).

## instanceof Family

`f.entityAdded` -- Dispatched when an entity is added to the family.

`f.entityRemoved` -- Dispatched when an entity is removed from the family.