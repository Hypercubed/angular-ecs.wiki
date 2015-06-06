Internally ngEcs uses [js-signals](https://millermedeiros.github.io/js-signals/) for events and messaging.  Signals are attached to the ngEcs engine, entities, and to entity families.

[Comparison between different Observer Pattern implementations](https://github.com/millermedeiros/js-signals/wiki/Comparison-between-different-Observer-Pattern-implementations)

## ngEcs

`.started`  -- Dispatched when `ngEcs.start()` is called.

`.stopped`  -- Dispatched when `ngEcs.stop()` is called.

`.updated`  -- Dispatched when the update loop is triggered (for example `ngEcs.$update()` or during the game loop).

`.rendered`  -- Dispatched when the render loop is triggered (for example `ngEcs.render()` or during the game loop).

## instanceof Entity

`.$componentAdded` -- Dispatched when an component is added to an entity (for example `entity.$add()`).

`.$componentRemoved` -- Dispatched when an component is added to an entity (for example `entity.$remove()`).

## instanceof Family

`.entityAdded` -- Dispatched when an entity is added to the family.

`.entityRemoved` -- Dispatched when an entity is removed from the family.