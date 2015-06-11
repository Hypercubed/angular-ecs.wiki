### (Never Asked Questions)

## Why?

There are many great game engines available for JavaScript. Many include all the pieces needed to develop games in JavaScript; a canvas based rendering engine, optimized and specialized game loop, pixel asset management, dependency injection, and so on. However, when developing a web game using AngularJS you may want to use only some parts of the game engine and leave other parts to Angular. To do this it often means playing tricks on the game engine to cooperate with AngularJS. Angular-ecs is a entity-component-system built for and with AngularJS. Angular-ecs was built to play nice with the angular architecture and to feel, as much as possible, like a native part of the angular framework.

## What?

Many ECS engines use linked lists internally to store game objects (entities, systems, etc).  They do this to optimize insertion and deletion.  These data structures don't play well with angular, especially angular directives.  The result of using another ECS engine is the need to constantly push ECS engine objects to JS Arrays for viewing in Angular.  I argue that if you are using angular for your view layer this costs outweighs the advantage during insert and delete (this is conjecture on my part, I could be wrong).  A second advantage is the ease of serialization.  ngEcs objects are easy to serialize to and from localstorage, a database, JSON files, or rest API.

## How?

The Entity-component-system (ECS) pattern is an architectural pattern often used in game development. The ECS pattern follows the Composition over inheritance principle allowing greater flexibility in defining game entities. In ECS every game Entity consists of one or more components which add additional behavior or functionality. Therefore the behavior of an entity can be changed adding or removing components.

## Should I use angular-ecs for my production AAA game?

No.  angular-ecs is still a work in progress and probably will never be used for high-end games.  Many things can change.  With that said I think angular-ecs is simple enough that you can easily use it prototype web games where you already intend on using AngularJS.

## When should I use angular-ecs?

If you want to make a web based game with the primary interface using AngularJS and/or you want to take advantage of AngularJS services and modules.  If your game's interface is not angular (for example rendered graphics in canvas) then there is likely better solutions out there.

## Where is the physics engine?  I needed collision detection.

At the moment angular ecs is a light-weight module for managing entities in angular.  By design it is easy to expand with custom systems and components.  I plan to eventually create some option system-component modules but for now they are roll your own.  Check out the [[examples]] for how this is done.

## But canvas is faster!

That is not a question...  Actually there is no reason you cannot use canvas within an angular application.  I'm sure ngEcs will work just fine with [pixi.js](http://www.pixijs.com/) and [easeljs](http://createjs.com/).  However, if you find that you are not using Angular systems at all then this engine is probably not right for you.

## What is with all the functions starting with dollar signs?

For entities, systems, and components I've chosen a pattern where functions and properties NOT starting with a $ are considered data (state).  This makes it easy to serialize these to and from local-storage, a database, or rest API.  Additionally, properties starting with an underscore are considered state, but not a component when attached to an entity.

## What! I was looking for web-components.

The components part of ngEcs has nothing to do with web components or Angular 2 components.

## I have a great idea to make angular-ecs better.

Again not a question... but great!  Pull requests and issues are appreciated.  You can also send me a message on gitter.  [![Join the chat at https://gitter.im/Hypercubed/angular-ecs](https://badges.gitter.im/Join%20Chat.svg)](https://gitter.im/Hypercubed/angular-ecs?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge)

## Can I give you lots of money so you can work on this project full time?

Yes. [![Gittip donate button](http://img.shields.io/gratipay/Hypercubed.svg)](https://www.gittip.com/hypercubed/ "Donate weekly to this project using Gittip")
[![Paypal donate button](http://img.shields.io/badge/paypal-donate-brightgreen.svg)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=X7KYR6T9U2NHC "One time donation to this project using Paypal")