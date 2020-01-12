# Install
## Community Applications unraid
* [Youtube guide installing CA on unraid](https://www.youtube.com/watch?v=su2miwZNuaU)
* [CA support unraid forums](https://forums.unraid.net/topic/38582-plug-in-community-applications/)

Go to the `apps` tab and search for `unraid-api` and install it.

## Manual
Add the following template url to your list in the Docker tab on unraid: 
https://github.com/ElectricBrainUK/docker-templates
Then when you go to add container it should be listed.

### Env variables
If you want to enable MQTT:

```
MQTTBroker Youre broker address or domain e.g. hassio 
MQTTPort e.g. 1883 
MQTTUser e.g. mqtt 
MQTTPass e.g. password
MQTTBaseTopic the base topic for all MQTT publishes e.g. homeassistant

For MQTT Over SSL:
MQTTSecure true
If using self signed:
MQTTSelfSigned true
MQTTRefreshRate time in seconds to poll for updates (default 20)
MQTTCacheTime time in minutes after which all entities will be updated in mqtt (default 1 hour)

``` 
Where to store the secure keys. If left blank the keys are kept in memory and will be destroyed each time the container is updated.
Set to config to have the data persisted
```
KeyStorage config
```