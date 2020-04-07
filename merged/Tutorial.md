# Quick Start

This engine uses [GameObjects] to run the game, somewhat similary to Unity.

To get you started follow this basic walking simulator:

## Player

Create a script called `Player.js` in the `/js/` folder:
```javascript
import GameObject from './engine/GameObject';
import {sprites} from './Assets';
import * as Input from './Input';

export default class Player extends GameObject {
	constructor() {
		super();
		this.position = {x: 20, y: 20}
		this.sprite = sprites.player;
	}

	update(tick) {
		this.position.x += Input.Axes.Horizontal.value;
		this.position.y += Input.Axes.Vertical.value;
	}
}
```

## Main

Edit the Main function in `Main.js` (found in `/js/`):
```javascript
import { main } from "./engine/run";
import GameObject from './engine/GameObject';
import Player from './Player';

window.main = main(() => {
	GameObject.init(new Player());
});

```

## Adding assets

Add a player sprite in `Assets.js` (found in `/js/`):
```javascript
export const sprites = {
	player: new Sprite("./media/player.png", [16,16])
};
```

Put the player image in the `/media/` folder.

<span style="background-color: lightgray; padding: 5px 5px 2px 5px; border-radius: 10px">
	<a href="./img/player.png" target="_blank">
		<img src="./img/player.png" height="16" width="16" alt="player.png" />
	</a>
</span>

Your file structure should look similar to this:
 - `index.html`
 - `media/player.png`
 - `js/`
   - `Player.js`
   - `Main.js`
   - `Assets.js`
   - `Input.js`
   - `engine/`
     - `run.js`
	 - `GameObject.js`
	 - `...`


## Finishing
And there you have it! If you've done everything as written above, you should now have a game where your player can walk around with the keyboard, gamepad or even on a phone (if you host it).

From here, you should check out the documentation for the components. They provide useful informations and examples on how to use them.

I suggest you check out some of these:
 - [Animator]
 - [Structs]
 - [NetworkManager] (If you want to get started of multiplayer games)
 - [Collider] (With this, you should check out the Collisions part of [Component] too)
 - [ParticleSystem]

For configuring the game settings, see [Input] and `Config.js`.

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