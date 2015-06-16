## Design goals

* light-weight and modular
* plays nice with AngularJS services and directives
* uses angular for DI
* take advantage of AngularJs untilities
* easy to serialize entities
* no special component type (anything can be a component)
* feels like part of angular
* don't fight angular or JavaScript
* understand and take advantage of browser optimization

## Current Features

* Light-weight ECS engine
* Signals based engine
* Entity (and entity families), system, and component manager
* Serializable state

## Planned Features

* Serialization helpers
* System priority maps to engine signals
* Engine/entity fsm
* Scene manager (sets of systems managed by fsm)
* Physics module
* DOM module
* Stats meter module
* Pixi or createjs/easeljs module
* Angular directives
* ReactJS components

## Ideas

* Object pooling
* Support Interpolated Physics Rendering (http://kirbysayshi.com/2013/09/24/interpolated-physics-rendering.html)
* Systems that execute in web-workers

## Really crazy ideas

* A system is an entity?
* Use Object.observe() instead of entity.$add/$remove! 