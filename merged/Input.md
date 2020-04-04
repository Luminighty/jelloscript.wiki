The input manager contains the input keys the player can use.
To configure it open `Input.js`

## Buttons
A dictionary consisting the possible keys. Just insert new entries to add more buttons.
```javascript
export const Buttons = {
	A: new Button(), 
	B: new Button(),
	X: new Button(),
	Y: new Button()
}
```

## Axes
A dictionary consisting the possible axes. Just insert new entries to add more axes.
```javascript
export const Axes = {
	Horizontal: new Axis(),
	Vertical:   new Axis()
}
```

## KeyboardControls 

This sets the default keyboard keys used for buttons and axes. For the possible values see [KeyboardEvent.code]. The keys should be the same as defined in `Buttons` and `Axes`.

Each object in the array define a player or the alias buttons.

```javascript
export const DefaultKeyboardControls = [
	{
		// Player 1
		Buttons: {
			A: "KeyX",
			B: "KeyY",
		},
		Axes: {
			Horizontal: AxisKeys("ArrowRight", "ArrowLeft"),
			Vertical:   AxisKeys("ArrowDown",  "ArrowUp"  ),
		}
	},
	{
		// Player 2
	}
];
```

## GamepadControls 

This sets the default gamepad buttons used. For the possible values see [GamepadButton]. The keys should be the same as defined in `Buttons` and `Axes`.

```javascript
export const DefaultGamepadControls = {
	Buttons: {
		A: 0,
		B: 1
	},
	Axes: {
		Horizontal: 0,
		Vertical: 1
	}
};
```

## TouchControls

This sets the layout for the Touch Controller. An array of object that defines the HTMLElements for `Buttons` and `Axes`. 

### type
Can be either `"Axis"` or `"Button"`
### key
The input's name.
 - For buttons it's a string  
 - For axes it's a pair of strings. First being horizontal, the second being vertical
### image: 
The source of the [Image]
### css
The styles as a string

```javascript
export const TouchInputs = [
	{
		type: "Axis",
		key: ["Horizontal", "Vertical"],
		image: "./media/input/axis.png",
		css: `
			left: 100px;
			bottom: 50px;
			position: absolute;
			background-color: #ffffff3d;
			border-radius: 9999px;
			z-index: 100;`
	},
	{
		type: "Button",
		key: "A",
		image: "./media/input/btn_a.png",
		css: `
			right: 50px;
			bottom: 50px;
			position: absolute;
			background-color: #ffffff3d;
			border-radius: 9999px;
			z-index: 100;`
	},
	// ...
];
```


## Axis Config

```javascript
let axisConfig = {
	1: {
		gravity: 0.3,
		sensivity: 0.5,
		dead: 0.1
	},
	0: {
		dead: 0.1
	}
}
```
Smaller numbers mean faster in this context
- gravity: The speed the axis will fall back to 0 
- sensivity: The speed the axis will reach 1, -1
- dead: The minimum value the axis needs in order to return anything other than 0

The first key represents the input mode where
{ GAMEPAD: 0, KEYBOARD: 1 }


## Mouse Config

### allowOutsideMousePosition
True if the game should receive mouse inputs from outside the canvas

```javascript
export const mouseConfig = {
	allowOutsideMousePosition: false
};
```

## Network Config

### enabled


```javascript
export const networkConfig = {
	enabled: true,
	host: "http://localhost",
	defaultConnectionLimit: 4,
};
```

<sub>See also [KeyboardEvent.code], [GamepadButton]</sub>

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