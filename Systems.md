TBR

Example System:

```
ngEcs.$s('physics', {
  $require: ['position', 'velocity'], // array of required component/property names
  $entityAdded(entity) {
    // This function is called whenever an entity with all components
    // is added to the engine or when a component is added that causes it
    // contain all components.
  },
  $entityRemoved(entity) {
    // This function is called whenever an entity with all components
    // is removed from the engine or when a component is removed that causes it
    // no longer contain both all components.
  },
  $started: function() {
    // called when a game is started (ngEcs.$start())
  },
  $stopped: function() {
    // called when a game is stopped (ngEcs.$stop())
  },
  $update: function (dt) {
    // called zero, once, or more times per update cycle depending on fps (ngEcs.$fps)
  },
  $updateEach: function (entity, dt) {
    // called zero, once, or more times per update cycle (depending on fps)
    // per entity per update cycle
  },
  $render: function () {
    // called once after the update cycle
  },
  $renderEach: function (entity) {
    // called once per entity per after the update cycle
  }
});
```