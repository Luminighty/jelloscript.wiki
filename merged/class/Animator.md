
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
class PlayerAnimator extends Animator {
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
class PlayerAnimator extends Animator {
	
	// ...

	animate() {
		// This will set the localposition.x value for the player.
		this.gameObject.localPosition.x = getKeyFrameValues(
			[0, 40, 80, 120],	// Keyframe positions
			[0,  2, -3,   0],	// Keyframe values (Returns the current value)
			0,					// Offset in ticks
			Animator.PROGRESSIONS.linear	// The function used for inbetweens
		);
	}
}

// You can also pass your own functions.

/**
 * 	lastValue : Number
 * 			The previous keyframe value
 * 	nextValue : Number
 * 			The keyframe value the animator approaches
 * 	percentage : The progress between the two values
 * */
function myProgression(lastValue, nextValue, percentage) {
	// This is the linear progression function
	const delta = nextValue - lastValue;
	return lastValue + (delta * percentage);
}
```
To help you visualize it, the animator will return these values using the current tick.

<a href="img/keyframevalue_graph_big.png" target="_blank">
	<img src="img/keyframevalue_graph.png" alt="Graph with the nodes [(0,0), (40,2), (80,-3), (120,0)]" />
</a>

> X axis - Frames  
> Y axis - Values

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