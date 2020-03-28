<sub>Extends [Collider]</sub>

A collider that uses rect as it's bounds

## Properties
| Name | Description | Type |
| --- | --- | --- |
| size | The size of the box | [Vector2] |
| offset | The offset for the box (`[0,0]` means it's centered) | [Vector2] |

## Usage Example:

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
<sub>See also [Collider], [CollisionCheckMethod], [String], [Vector2], [Rect], [Boolean], [Number]</sub>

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