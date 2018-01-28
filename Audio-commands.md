List of commands we will be talking about:
* /openaudio play
* /openaudio stop
* /openaudio toggle
* /openaudio skipto
* /openaudio setvolume
* /openaudio loop
***

>**/openaudio play**

This command is used to start sounds.

Ussage: `/openaudio play <selector/name> <url> [id] [mode]`
* **`<selector/name>`** A name or selector, read more here: [Selectors wiki](https://github.com/Mindgamesnl/OpenAudioMc/wiki/Player-selectors)
* **`<url>`** A url to a sound source, Supported formats are _mp3, live mp3, soundcloud_. We recomend [AudioLoad](https://audioload.nl/) or [SoundCloud](https://soundcloud.com/) for audio hosting.
* **`[id]`** An optional sound id, used to directly target a sound, example: `mysound`
* **`[mode]`** An optional mode to play in, a list of modes can be found here: [mode list](https://github.com/Mindgamesnl/OpenAudioMc/wiki/Play-modes)

Example: `/openaudio play @a https://audioload.nl/sound/763834.mp3 mysound sync`

***

> /openaudio stop

This command is used to stop all sound or a specific sound.

Ussage: `/openaudio stop <selector/name> [id]`
* **`<selector/name>`** A name or selector, read more here: [Selectors wiki](https://github.com/Mindgamesnl/OpenAudioMc/wiki/Player-selectors
* **`[id]`** An optional sound id to stop a single sound, leave empty to stop all sounds
Example: `/openaudio stop @a mysound`

***

> /openaudio toggle

This command is used to toggle a sound (play and pause).

Ussage: `/openaudio toggle <selector/name> <id>`
* **`<selector/name>`** A name or selector, read more here: [Selectors wiki](https://github.com/Mindgamesnl/OpenAudioMc/wiki/Player-selectors
* **`<id>`** The sound id to target.
Example: `/openaudio toggle @a mysound`

***

> /openaudio skipto

This command is used to skip to a part in a sound

Ussage: `/openaudio skipto <selector/name> <id> <time>`
* **`<selector/name>`** A name or selector, read more here: [Selectors wiki](https://github.com/Mindgamesnl/OpenAudioMc/wiki/Player-selectors
* **`<id>`** The sound id to target.
* **`<time>`** Time in seconds.
Example: `/openaudio skipto @a mysound 60`

***

> /openaudio setvolume

Force the volume of a sound or the players global volume.

Ussage: `/openaudio settvolume <selector/name> <volume> [id]`
* **`<selector/name>`** A name or selector, read more here: [Selectors wiki](https://github.com/Mindgamesnl/OpenAudioMc/wiki/Player-selectors
* **`<volume>`** A number between 1 and 100.
* **`[id]`** A optional sound id, leave blank to change global volume.
Example: `/openaudio setvolume @a 100 mysound`

***

> /openaudio loop

Play a looping sound.

Ussage: `/openaudio loop <selector/name> <url>`
* **`<selector/name>`** A name or selector, read more here: [Selectors wiki](https://github.com/Mindgamesnl/OpenAudioMc/wiki/Player-selectors
* **`<url>`** A url to a sound source, Supported formats are _mp3, live mp3, soundcloud_. We recomend [AudioLoad](https://audioload.nl/) or [SoundCloud](https://soundcloud.com/) for audio hosting.
Example: `/openaudio loop @a https://audioload.nl/sound/763834.mp3`