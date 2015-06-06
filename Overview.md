## Entity-Component-System Terminology

[[Entities]]: An entity is a general purpose game object. In ngEcs an entity is a JavaScript object that contains a unique id (the `_id` property) and properties corresponding to components.

[[Components]]: A component is the raw data and behavior for one aspect of the game object. In ngEcs an components is a JavaScript object property attached to an entity.  Any property of an entity that does not begin with an underscore or an dollar sign is considered a component.

[[Systems]]: A system is a set of functions and properties that performs global actions on game entities.  In ngEcs systems are defined by a configuration object that is added to the game engine.  When a systems is added to the engine various signal listeners are added to the game engine and to (if required) to the cooresponding family based on the system definition.

## ngEcs specific

[[Components|components]] constructors: In ngEcs components constructors are component definitions registered with the game engine.  Component constructors are either JavaScript classes or a class prototype.  Components constructors do not need to be registered.

[[Families]]: Families are cached sets of entities that match a list of required components. They are automatically generated as needed or as requested by the game developer.