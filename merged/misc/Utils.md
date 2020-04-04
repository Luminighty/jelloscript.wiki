Collection of functions, that can be used to make development easier.


# decide
Picks a random number from a weighted array.
```javascript
import * as Utils from "./engine/Utils";

// The weights are passed as an array of numbers
// Here index will be a number between [0..2]
const index = Utils.decide([1, 10, 20]);

// You can pass in the values too, which will pair up with the weights
// Here the value will be either "rare", "uncommon" or "common"
const value = Utils.decide([  1,       10,        20], 
						   ["rare", "uncommon", "common"]);
```

# moveTowards
Calculates a position between the two values moving no farther than the distance specified by maxDelta

```javascript
import * as Utils from "./engine/Utils";

let current = 3;
let target = 5;
let maxDelta = 1;
Utils.moveTowards(current, target, maxDelta) // 4

// If the maxDelta is bigger than the delta, it returns the target
maxDelta = 10;
Utils.moveTowards(current, target, maxDelta) // 5


// It supports Vector2 too
current = new Vector2(0, 0);
target =  new Vector2(3, 0);
maxDelta = 1;
Utils.moveTowards(current, target, maxDelta) // new Vector2(1, 0)
```
# toDegree/toRadian
Converts a number between degree and radian
```javascript
import * as Utils from "./engine/Utils";

// The result is 180
const deg = Utils.toDegree(Math.PI);

// The result is PI
const rad = Utils.toRadian(180);
```

# mobileAndTabletCheck
Returns whenever the player is on a mobile/table or PC
```javascript
import * as Utils from "./engine/Utils";

const isOnPhone = Utils.mobileAndTabletCheck();
if (isOnPhone) {
	// Code if the player is on phone or tablet (Touch screen controls)
} else {
	// Code if the player is on PC (Keyboard/Gamepad controls)
}
```
# asFunction
Wraps the value in a function. If the value is already a function it returns it.
```javascript
import * as Utils from "./engine/Utils";

// This will always return 10
let f1 = Utils.asFunction(10);
console.log(f1()); // 10

// This will call the callback passed inside the function
let f2 = Utils.asFunction(() => Math.random());
console.log(f2()); // 0..1

// You can pass in a default value, in case the first one can be null
let f3 = Utils.asFunction(null, 15);
console.log(f3()); // 3
```
# GameTimeout
Same as setTimeout() or clearTimeout(), but uses the ingame ticks.
```javascript
import * as Utils from "./engine/Utils";

Utils.setGameTimeout(() => {
	console.log("Printed after 60 ticks");
}, 60);

let timeout = Utils.setGameTimeout(() => {
	console.log("This was stopped, and will never be called");
}, 10);
Utils.clearGameTimeout(timeout);
```
# GameInterval
Same as setInterval() or clearInterval(), but uses the ingame ticks.
```javascript
import * as Utils from "./engine/Utils";

Utils.setGameInterval(() => {
	console.log("Printed after 60 ticks. It will print again soon");
}, 60);


let interval = Utils.setGameInterval(() => {
	console.log("This was stopped, and will never be called");
}, 10);
Utils.clearGameInterval(interval);
```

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