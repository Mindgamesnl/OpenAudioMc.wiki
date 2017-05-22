List of commands we will be talking about:
* /openaudio hue set
* /openaudio hue effect
***

>**/openaudio hue set**

Change the hue lights of a player.

Ussage: `/openaudio hue set <selector/name> <rgba> [id]`
* **`<selector/name>`** A name or selector, read more here: [Selectors wiki](https://github.com/Mindgamesnl/OpenAudioMc/wiki/Player-selectors)
* **`<rgba>`** A rgba color code, opacity is brightnes and please remove all spaces if your code has any.
* **`[id]`** A number from 1 to 3 to select which licht to target, leave blank to target all lights.
Example: `/openaudio hue set @a rgba(0,0,255,255)`

***

>**/openaudio hue effect**

Start a cool light effect for a player

Ussage: `/openaudio hue effect <effect> <selector/name>`
* **`<effect>`** The effect to start, options: `(strobe) blink`, `(sycle colors) cycle` and `stop`.
* **`<selector/name>`** A name or selector, read more here: [Selectors wiki](https://github.com/Mindgamesnl/OpenAudioMc/wiki/Player-selectors)
Example: `/openaudio hue effect blink @a`
