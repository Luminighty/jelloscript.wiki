<sub>Extends [Component]</sub>

The super class for every GameObject

## Properties
| Name | Description | Type |
| --- | --- | --- |
| position | The position of the object  | [Vector2] |
| localPosition | The position of the object relative to it's parent | [Vector2] |
| parent | The parent object of the object | [GameObject] |
| size | The size of the object, this is used for collision and rendering by default  | [Vector2] |
| enabled | If set to false the object won't call `update()` and won't be shown in the game | [Boolean]
| hidden | If set to true the object won't be rendered, however it will still call the `update()` method | [Boolean]
| sprite | The sprite to be rendered | [Sprite]
| spriteRect | Stores the sprite's rect, should be updated when sprite is called | [Rect]
| spriteFlipX | True if the sprite should be flipped on the X axis | [Boolean]
| spriteFlipY | True if the sprite should be flipped on the Y axis | [Boolean]
| spriteAlpha | The transparency of the sprite `[0.0 .. 1.0]` | [Number]
| components | The attached components | [Component]\[\] |


## Methods
| Name | Description | Returns |
| --- | --- | --- |
| update | Called every tick | |
| destroy | Destroys the gameobject with it's components |
| addComponent | Attaches the component passed as a parameter to the gameobject | [Component]
| removeComponent | Removes the attached component from the gameobject |
| getComponent | Returns a component of the type passed that's attached to a gameobject (otherwise null) | [Component]
| getComponents | Returns every attached component of the type passed | [Component]\[]
| onEnabled | Called whenever the object was active and got disabled. Note it isn't called on initialization. Use the constructor for that |
| onDisabled | Called whenever the object was deactive and got activated |
| onHidden | Called whenever the object was shown and got hidden |
| onShown | Called whenever the object was hidden and got shown |
| onDestroy | Called whenever the object was destroyed |
| GameObject.init(GameObject) | Adds the gameobject to the gameObjects list |

## Usage Example:
```javascript
import GameObject from './engine/GameObject';
import {sprites} from './engine/Sprite';
import * as Input from './engine/input';

// It isn't necessary to export it, however it's very likely that you'll have to access it at one point in a different file
export default class Player extends GameObject {
	constructor() {
		super();
		this.position = {x: 10, y: 10};
		this.sprite = sprites.player;
	}

	// Called every tick
	update(tick) {
		this.position.x += Input.Axes.Horizontal.value;
		this.position.y += Input.Axes.Vertical.value;
	}

	onEnabled() {
		console.log("Player enabled");
	}
}

// initializing a player object
GameObject.init(new Player());
```

<sub>See also [Component], [Sprite], [Vector2], [Rect], [Boolean], [Number]</sub>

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
[NetworkManager]: Networking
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
[GamepadButton]: https://developer.mozilla.org/en-US/docs/Web/API/Gamepad