<sub>Extends [Component]</sub>

Used for creating (usually) random visual effects.

## Properties
| Name | Description | Type |
| --- | --- | --- |
| particles | Particles the component can spawn | [Particle]\[\] |
| delay | Delay between spawning | [Number] |
| burst | The amount of particles to spawn for each cycle | [Number] |

## Methods
| Name | Description | Returns |
| --- | --- | --- |
| nextIndex | Selects the next particle to spawn | [Number] |
| addParticle | Pushes a particle into the particles array |  |

> The particle system uses [asFunction] for most of the properties (See `Type | Function` type). You can decide to pass either a value, which will then be used, or a callback which will be called an excepts a value of the same type to be returned. 

## Usage Example:
```javascript
import { ParticleSystem, Particle } from "./engine/ParticleSystem";

/*
	options.position: 		Vector2 | Function,
		The initial offset position
	options.velocity: 		Vector2 | Function, 
		The initial velocity
	options.gravity: 		Vector2 | Function, 
		The change of velocity over time
	options.size: 			Vector2 | Function,
		The size of a particle
	options.lifespan: 		Number  | Function,
		The length of one particle's life
	options.sprite: 		Sprite  | Function,
		The sprite to render
	options.spriteRect:		Rect    | Function,
		The rect on the sprite
	options.spriteAlpha:	Number  | Function,
		The transparency of a sprite
	options.renderingLayer: Number
		The layer to render it on
*/
const particle = new Particle(
	options: {
		position, velocity, gravity, size, lifespan
		sprite, spriteRect, spriteAlpha, renderingLayer
	}
);

/*
	options.particles: 	Particle[]
		Particles the component can spawn
	options.nextIndex: 	Function(particles.length)
		A callback that returns the next particle's index. The length of the array is passed as an argument for easier access
		default: Random integer between [0..length)
	options.delay: 		Number | Function
		The delay between spawning cycles
		default: 20
	options.burst: 		Number | Function
		The amount of particles to spawn in one cycle
		default: 1
	enabled : Boolean
		default: false
*/
const system = new ParticleSystem(
	options: {
		particles,
		delay,
	}, 
	enabled
);

// Attach the particle system.
player.addComponent(system);
```

## asFunction Example
```javascript
const particle = new Particle({
	// Here we pass a callback
	position: () => new Vector2(Math.random() * 10, 0),
	// Here we pass a static value
	velocity: new Vector(10, 10),
});
```

<sub>See also [Component], [Vector2], [asFunction], [Number]</sub>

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