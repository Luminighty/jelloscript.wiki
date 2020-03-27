# Sprite Label

Used at sprite sheets for easier access
 - "LABEL1" : Vector2
 - "LABEL2" : Vector2
 - "LABEL3" : Vector2
 - ...

A sprite label is a dictionary of keys associated with a Vector2
The keys are required to be uppercase. (0,0) is the top-left sprite.


```javascript
let spriteLabel = {
	"WALK": {x:0, y:0},
	"RUN": {x:1, y:0},
	"IDLE": {x:3, y:1}
}; 
```
<sub>See [Sprites]</sub>

[Back to Sections]

<!-- Files -->
[Quick Start]: Tutorial.md
[Inputs]: Input.md

<!-- Classes -->
[GameObject]: /class/GameObject.md
[Component]: /class/Component.md
[Animator]: /class/Animator.md
[Sprite]: /class/Sprite.md
[Sound]: /class/Sound.md
[Resource]: /class/Resource.md

<!-- Structs -->
[Structs]: /structs/Structs.md
[Vector2]: /structs/Vector2.md
[Rect]: /structs/Rect.md
[Sprite Labels]: /structs/SpriteLabel.md

<!-- Misc -->
[Back to Sections]: /Home.md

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