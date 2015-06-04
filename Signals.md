# ngEcs Signals

Internally ngEcs uses js-signals for events and messaging.  Signals are attached to the ngEcs engine, entities, and to entity families.

## The following signals are attached to the ngEcs engine:

`ngEcs.started`  -- Dispatched when ngEcs.start() is called.

`ngEcs.stopped`  -- Dispatched when ngEcs.stop() is called.

`ngEcs.updated`  -- Dispatched when the update loop is triggered (for example `ngEcs.$update()` or during the game loop).

`ngEcs.rendered`  -- Dispatched when the render loop is triggered (for example `ngEcs.render()` or during the game loop).

## The following signals are attached to the entities:

`entity.$componentAdded` -- Dispatched when an component is added to an entity (for example `entity.$add()`).

`entity.$componentRemoved` -- Dispatched when an component is added to an entity (for example `entity.$remove()`).

## The following signals are attached to the entity families:

`family.entityAdded` -- Dispatched when an entity is added to the family.

`family.entityRemoved` -- Dispatched when an entity is removed from the family.