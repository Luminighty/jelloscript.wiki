
The NetworkManager is a collection of functions used for handling the online part of the game.

```javascript
import NetworkManager from "./engine/Networking";

NetworkManager.host(lobbyName, options = {}, connectionLimit = 8);

// One of the lobbies found in NetworkManager.lobbies
NetworkManager.connect(lobby);
```

## Lobbies

```javascript
import NetworkManager from "./engine/Networking";


const storedLobbies = NetworkManager.lobbies;


NetworkManager.refreshLobbies(options);


NetworkManager.onLobbiesRefreshed(onRefreshed);

function onRefreshed(lobbies) {
	console.log(lobbies);
}
```

## States
```javascript
import NetworkManager from "./engine/Networking";

NetworkManager.setStateGetter(function() {
	return {...};	// The current state of the world
});

NetworkManager.setStateSetter(function(state) {
	// Set the state of the world from the variable 'state'
	// It's the same as the one returned from setStateGetter
});

NetworkManager.updateState();
```
## Messaging
```javascript
import NetworkManager from "./engine/Networking";

NetworkManager.onMessage(type, function(...) {

});

NetworkManager.sendMessage(type, ...additionaldata);
```

```javascript
import NetworkManager from "./engine/Networking";

if (NetworkManager.isOnline()) {
	// This block runs if socket.io was found
}
```


<sub>See also []</sub>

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