
<sub>Implementing classes: [GameObject], [Collider], [Animator], [Camera], [ParticleSystem]</sub>

Base class for every component.

## Properties
| Name | Description | Type |
| --- | --- | --- |
| gameObject | The gameObject the component is attached to | [GameObject] |
| enabled | Sets whenever the component's update method is called or not. | [Boolean] |
| id | A unique id used for equality check | [Number] |

## Methods
| Name | Description | Returns |
| --- | --- | --- |
| equals | Compares the other object's id to itself | [Boolean] |
| onEnabled | Called when the component's state is set to enabled |  |
| onDisabled | Called when the component's state is set to disabled |  |
| onDestroy | Called whenever the component was destroyed |  |
| start | Called after the constructor | |
| update | Called every frame | |
| onCollisionEnter | Called when the gameobject starts colliding with another collider | |
| onCollisionStay | Called every frame when the gameobject collides with another collider | |
| onCollisionExit | Called when the gameobject stops colliding with another collider  |  |
| onTriggerEnter | Called when the attached gameobject enters a trigger |  |
| onTriggerStay | Called every frame when the attached gameobject is in a trigger |  |
| onTriggerExit | Called when the attached gameobject leaves a trigger |  |

## Static Methods
| Name | Description | Returns |
| --- | --- | --- |
| destroy | Destroys the gameObject attached to the object with delay |  |
| equals | Class-level equality check. Used if either objectA or objectB can be null | [Boolean] |


## Usage Example:
```javascript
import Component from './engine/Component';

class MyComponent extends Component {
	constructor(gameObject, enabled) {
		super(gameObject, enabled);
	}

	start() {
		console.log("Ready to work!");
	}

	// The current game tick is passed for easier access
	update(tick) {
		console.log("I'm enabled!");
	}
}
```

### Collisions

Each component has a function that's called whenever some kind of collision occurs.

> onCollisionStay, onCollisionExit, onTriggerEnter, onTriggerStay, onTriggerExit are used the same way.
```javascript

class MyComponent extends Component {
	
	// ...

	// other : Collider
	onCollisionEnter(other) {
		console.log(`I've been hit by ${other}`);
	}
}

```

<sub>See also [Number], [Boolean]</sub>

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
[GamepadButton]: https://developer.mozilla.org/en-US/docs/Web/API/Gamepad