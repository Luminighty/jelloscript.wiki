
<sub>Extends [Component]</sub>

Base class for animators.

**EVERY OBJECT CAN ONLY HAVE 1 ANIMATOR** 

## Properties
| Name | Description | Type |
| --- | --- | --- |
| sprite | The sprite to render. (This overwrites the gameObject's sprite) | [Sprite] |
| spriteRect | The spriteRect for rendering the sprite. (This overwrites the gameObject's sprite) | [Rect] |
| tick | The current game tick for easier access | [Number] |

## Methods
| Name | Description | Returns |
| --- | --- | --- |
| animate | An abstract method which should set the sprite and the spriteRect. Called every frame |  |
| getKeyFrameValue | Returns a value based on the keyframes passed through the parameters. Used for keyframe animations | Any |


## Usage Example:
> This class should be considered an abstract class. It's much easier to write the animator in a custom class that inherits from this. However, for the sake of simplicity we instantiate objects from the Animator class at the constructor section.
### Constructor
```javascript
import Animator from './engine/Animator';

/*
	gameObject : GameObject
			The parent gameobject. It can be null.
	sprite : Sprite
			The default sprite
	spriteRect : Rect
			The default rect
*/
let anim = new Animator(gameObject, sprite, spriteRect);
```

### Real Example
```javascript
class PlayerAnimator extends Component {
	constructor() {
		super(null, sprite, sprite.getSpriteRect(0,0));
		this.movement = Vector2.zero;
	}

	animate() {
		if (this.movement.magnitude > 0.1) {
			// Calculate the rect offset using this.tick
			const frame = (this.tick / 30) % 4;
			// Set the spriteRect using the frame and "move" as label
			this.spriteRect = sprites.player.getSpriteFromLabel("move", frame, 0);
		} else {
			// Set the spriteRect to the idle frame
			this.spriteRect = sprites.player.getSpriteFromLabel("idle", 0, 0);
		}
	}
}
```

### getKeyFrameValues
```javascript
// MISSING DOCUMENTATION
```
<sub>See also [Component], [Sprite], [Rect], [Number], [GameObject], [Rect]</sub>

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