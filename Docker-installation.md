# Install
## Community Applications unraid
* [Youtube guide installing CA on unraid](https://www.youtube.com/watch?v=su2miwZNuaU)
* [CA support unraid forums](https://forums.unraid.net/topic/38582-plug-in-community-applications/)

Go to the `apps` tab and search for `unraid-api` and install it.

## Manual
Add the following template url to your list in the Docker tab on unraid: 
https://github.com/ElectricBrainUK/docker-templates
Then when you go to add container it should be listed.

## MQTT:
### Env variables
| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| MQTTBroker | string | **Required** | Your broker address or domain e.g. hassio 
| MQTTPort | number | **Required** | 1883 (Plain) / 8883 (SSL on hassio)
| MQTTUser | string | none | MQTT username.
| MQTTPass | string | none | MQTT password.
| MQTTBaseTopic | string | homeassistant | The base topic for all MQTT publishes e.g. `homeassistant`.
| MQTTSecure | boolean | false | For MQTT Over SSL set to `true`
| MQTTSelfSigned | boolean | false | If you are using a self signed certificate set to `true`.
| MQTTRefreshRate | number | 20 | Time in seconds to poll for updates.
| MQTTCacheTime | number | 60 | Time in minutes after which all entities will be updated in MQTT.
| KeyStorage | string | config | Where to store the secure keys. If left blank the keys are kept in memory and will be destroyed each time the container is updated. Set to config to have the data persist.
| Docker Port mapping | number | 3005 | Default web-UI port. Container 80:3005 Host
