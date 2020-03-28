<sub>Extends [Component]</sub>

The object that renders the world for the player to see. Used if you want to scroll the screen, or to follow objects.

## Methods
| Name | Description | Returns |
| --- | --- | --- |
| toScreenPosition | Converts a world position to screen position | [Vector2] |
| toWorldPosition | Converts a screen position to world position | [Vector2] |

## Static Properties
| Name | Description | Type |
| --- | --- | --- |
| main | The main camera used for rendering | [Camera] |

## Static Methods
| Name | Description | Returns |
| --- | --- | --- |
| toScreenPosition | Converts a world position to screen position using the main camera | [Vector2] |
| toWorldPosition | Converts a screen position to world position using the main camera | [Vector2] |

> If a main camera doesn't exist, then these functions return the same [Vector2]

## Usage Example:
```javascript
/*
	isMainCamera : Boolean
		Whenever to set the main camera to be this new one.
		By default it's false
*/
const camera = new Camera(isMainCamera);
```
> Since this is a component, you have to attach it to a GameObject.
```javascript
class Player extends GameObject {
	constructor() {
		super();

		// Attach a camera to the player and set it to be the main camera
		this.camera = this.addComponent(new Camera(true));
	}
}
```
<sub>See also [Component], [Vector2]</sub>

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