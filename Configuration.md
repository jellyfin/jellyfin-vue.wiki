Besides the settings that can be configured through the client itself (by clicking the user profile image at the top left), which are described in the interface itself, there are internal settings mostly meant for admins and advanced users to further configure the behaviour of the client.

## What you can configure

* **Default servers**: Jellyfin servers that will be always available through the server selection menu. Before setting this value, test
if the server URL is accesible and valid for Jellyfin Vue by adding the server manually.
* **Disable server selection screen**: If you want to allow switching between servers. Best used alongside the default servers.

    ⚠️ **When that screen it's disabled, the following situations will leave the client in an endless loading state if:**

    - No default servers have been provided
    - The first default server provided can't be reached

* **Router mode**: Whether to use the hash or history mode. Hash adds a shebang (#) to the URL routes, while history does not. More information at [Vue Router's docs](https://router.vuejs.org/guide/essentials/history-mode.html).

    ⚠️History mode requires additional configuration in your webserver, specially if you're serving it in a subpath like `https://domain.tld/vue`. See [this](https://router.vuejs.org/guide/essentials/history-mode.html#nginx) as an starting point.

### Non Docker-based setups

If **you're not** running Jellyfin Vue in our official Docker container (regardless if server is running through Docker or not), you must edit the ``config.json`` file that it's located at the root of the directory where you deployed Jellyfin Vue.

| **Property**        	|          **Type**          	| **Default value** 	| **Example**                                 	|
|---------------------	|:--------------------------:	|-------------------	|---------------------------------------------	|
| `defaultServerURLs` 	| Array                      	| `[]`              	| `['demo.jellyfin.org', '192.168.0.5:8096']` 	|
| `allowServerSelection`| Boolean                      	| `true`              	| `false`                                     	|
| `routerMode`        	| String: `hash` \| `history` 	| `hash`            	| `"hash"`                                     	|

The default value of `hash` for the Vue Router provides a sane default for all the environments, as it doesn't require any additional configuration.

### Docker-based setups

Configuration is performed by using environment variables. Under the hood, those environment variables are going to be written into ``config.json``
in a way the frontend can understand, as explained in the section above

| **Environment variable** 	|             **Description**             	| **Example**                         	|
|--------------------------	|:---------------------------------------:	|-------------------------------------	|
| `DEFAULT_SERVERS`        	| Comma separated string with server urls 	| `demo.jellyfin.org,192.168.0.5:8096` 	|
| `DISABLE_SERVER_SELECTION`    | Either `0` (false) or `1` (true)      	| `1`                                  	|
| `HISTORY_ROUTER_MODE`    	| Either `0` (hash) or `1` (history)      	| `1`                                  	|

By default, the webserver inside the Docker image is preconfigured to work with history mode. Hence, **history mode is enabled by default**.