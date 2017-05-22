Worldguard regions!

With our region function you can assign sound to regions, the player hears the sound when in the region and the sound fades out when leaving the region.

This tutorial assumes you allready have a worldguard region created.


List of commands we are talking about:
* /openaudio region create
* /openaudio region delete

and optional id's

***

>**/openaudio region create**

This command is used to assing music to a region.

Ussage: `/openaudio region create <region name> <url>`
* **`<region name>`** The name of your worldguard region to link the sound to
* **`<url>`** A url to a sound source, Supported formats are _mp3, live mp3, soundcloud_. We recomend [AudioLoad](https://audioload.nl/) or [SoundCloud](https://soundcloud.com/) for audio hosting.

Example: `/openaudio region create myregion https://audioload.nl/sound/763834.mp3`

***

>**/openaudio region delete**

Remove the sound of a region.

Ussage: `/openaudio region delete <region name>`
* **`<region name>`** The name of your worldguard region to remove the sound from

Example: `/openaudio region delete myregion`

***

>**id's**

You can also control the region music via the play command, just taget `oa_region` as your sound id