<sub>Extends [Component]</sub>

<sub>Implementing classes: [BoxCollider]</sub>

The abstract class for collision detection.

> Please note that in the future this component might be deprecated, for a better system.

## Properties
| Name | Description | Type |
| --- | --- | --- |
| tag | The collider's tag used at collisionMatrix | [String] |
| isTrigger | If set, the collider won't prevent movement, and will call the trigger events instead | [Boolean] |
| collisions | The current collisions. These ones will call onCollisionStay | [Collider]\[\] |
| collisionCheckMethod | When to check for collisions | [CollisionCheckMethod] |
| ignoreTagMatrix | The tags to ignore based on tag | [String]\[\] |


## Methods
| Name | Description | Returns |
| --- | --- | --- |
| canCollide | Checks if the 2 collider can collide with eachother. (They can collide if they're both enabled and not ignored by their tags) | [Boolean] |
| updateCollision | Updates the collision and calls their events (OnCollisionEnter, OnCollisionStay, OnTriggerExit, ...). Returns `true` if there was a non-tirgger collision  | [Boolean] |
| collides | An abstract method, that determines whenever two Collider collides | [Boolean] |

## CollisionCheckMethod
An enum that tells the collider when to update itself.
```javascript
import {COLLISION_CHECK_METHOD} from "./Collider";

COLLISION_CHECK_METHOD = {
	/** The collision will be checked every frame the collider is enabled */
	EVERY_FRAME: 0,
	/** The collision will be checked every time the gameObject's position is changed */
	ON_MOVED: 1,
	/** The collision will be checked only when updateCollision() is called */
	MANUAL: 2
};
```

## Usage Example:
```javascript
import GameObject from './engine/GameObject';
import { colliderTags } from './Config';
import BoxCollider from './engine/BoxCollider';

class Player extends GameObject {
	constructor() {
		super();

		/*
			Since Collider is an abstract class, we have to instantiate one of it's implementing classes.

			colliderTag : String
				One of the values from colliderTags
			size : Vector2
				The size of the collider
			offset : Vector2
				Offset for the collider. [0,0] means it's centered
				Default: [0,0]
			isTrigger : Boolean
				Sets the isTrigger variable
				Default: false
			collisionCheckMethod : CollisionCheckMethod
				When to update the collider
				Default: ON_MOVED
		*/
		const collider = new BoxCollider(colliderTag, size, offset, isTrigger, collisionCheckMethod);

		// We have to attach it to the player
		this.addComponent(collider);
	}
}
```
<sub>See also [Component], [BoxCollider], [String], [Boolean]</sub>

[Back to Sections]

<!-- Files -->
[Home]: Home
[Quick Start]: Tutorial
[Input]: Input

<!-- Classes -->
[GameObject]: GameObject
[Component]: Component
[Animator]: Animator
[Collider]: Collider
[CollisionCheckMethod]: Collider
[BoxCollider]: BoxCollider
[ParticleSystem]: ParticleSystem

[Sprite]: Sprite
[Sound]: Sound
[Resource]: Resource

<!-- Structs -->
[Structs]: Structs
[Vector2]: Vector2
[Rect]: Rect
[Sprite Labels]: SpriteLabel

<!-- Misc -->
[Back to Sections]: Home
[EventHandler]: EventHandler
[Camera]: Camera
[NetworkManager]: NetworkManager
[Debug]: Debug
[Utils]: Utils
[asFunction]: Utils#asFunction


<!-- External Links -->
[Boolean]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean
[Number]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number
[String]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String

[Element]: https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement
[AudioElement]: https://developer.mozilla.org/en-US/docs/Web/API/HTMLAudioElement
[Image]: https://developer.mozilla.org/en-US/docs/Web/API/HTMLImageElement
[Promise]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise

[KeyboardEvent.code]: https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/code
[GamepadButton]: https://developer.mozilla.org/en-US/docs/Web/API/Gamepad/axes