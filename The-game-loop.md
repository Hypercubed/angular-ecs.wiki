The ngEcs game engine is signal based (see [[here|Signals]]).  When `ngEcs.start()` is called the `ngEcs.started` signal is dispatched and game loop is initiated.  The game loop will run continuously until `ngEcs.$stop()` method is called.

The following is an outline of the game engine loop:

* `ngEcs.$start()`
  * `ngEcs.started` is dispatched
  * A frame tick is scheduled for the next [animation frame](http://www.paulirish.com/2011/requestanimationframe-for-smart-animating/) or ~16ms depending on the browser support.
    * The amount of time since the last frame is calculated and added to any remaining time from the last frame
    * The `ngEcs.updated` signal is dispatched zero, once, or more times as needed depending on the desired update frames per second (as set in ngEcs.$fps, 60 by default).
    * The `ngEcs.rendered` signal is dispatched once.
    * `$rootScope.asycApply()` is called to update the angular GUI.  (actually $rootScope.asycApply is a low priority listener attached to ngEcs.rendered)
  
See [Fixing Our Timestep](http://codeincomplete.com/posts/2013/12/4/javascript_game_foundations_the_game_loop/#fixing-our-timestep)