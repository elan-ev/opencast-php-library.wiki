This class contains a REST API call to the `/capture-admin` endpoint.

# Namespace
It is accessible under `OpencastApi\Rest` namespace.

# How to use
1. In `OpencastApi\OpenCast` as its property with [OpenCast properties naming convention](https://github.com/elan-ev/opencast-php-library#opencast-class-properties):
```php
use OpencastApi\OpenCast;
$opencastApi = new OpenCast($config);
$ocCaptureAdmin = $opencastApi->captureAdmin;
...
```
2. Direct instantiation:
```php
use OpencastApi\Rest\OcRestClient;
use OpencastApi\Rest\OcCaptureAdmin;
$ocRestClient = new OcRestClient($config);
$ocCaptureAdmin = new OcCaptureAdmin($ocRestClient);
...
```
# Functions
Consumable functions are listed below:

## `getAgentState($name, $format = '')` 
Returns the state of a given capture agent. (JSON by default | XML on demand) [More Detail](https://moodle-opencast.opencast-niedersachsen.de/docs.html?path=/capture-admin#getAgent-1)
* `$name` (string) Name of the capture agent
* `$format` (string) (optional) The output format (json or xml) of the response body. (Default value = 'json')

* Returns an array: `['code' => 200, 'body' => ' {agentState}]`

## `getAgentCapabilities($name, $format = '')` 
Returns the capabilities of a given capture agent. (JSON by default | XML on demand) [More Detail](https://moodle-opencast.opencast-niedersachsen.de/docs.html?path=/capture-admin#getAgentCapabilities-2)
* `$name` (string) Name of the capture agent
* `$format` (string) (optional) The output format (json or xml) of the response body. (Default value = 'json')

* Returns an array: `['code' => 200, 'body' => ' {An XML (text) or JSON (Object) representation of the agent capabilities }]`

## `getAgentConfiguration($name, $format = '')` 
Returns the capabilities of a given capture agent. (JSON by default | XML on demand) [More Detail](https://moodle-opencast.opencast-niedersachsen.de/docs.html?path=/capture-admin#getAgentConfiguration-3)
* `$name` (string) Name of the capture agent
* `$format` (string) (optional) The output format (json or xml) of the response body. (Default value = 'json')

* Returns an array: `['code' => 200, 'body' => ' {An XML (text) or JSON (Object) representation of the agent configuration}]`

## `recordings()` 
Return all registered recordings and their state. (JSON by default | XML on demand) [More Detail](https://develop.opencast.org/docs.html?path=/capture-admin#getAllRecordings-4)

* Returns an array: `['code' => 200, 'body' => '{an array of all known recordings}']`


## `getAgents($format = '')` 
Return all of the known capture agents on the system. (JSON by default | XML on demand) [More Detail](https://develop.opencast.org/docs.html?path=/capture-admin#getKnownAgents-5)
* `$format` (string) (optional) The output format (json or xml) of the response body. (Default value = 'json')

* Returns an array: `['code' => 200, 'body' => ' {An XML (text) or JSON (Object) representation of all of the known capture agents}]`



## `getRecording($recordingId, $format = '')` 
Return the state of a given recording. (JSON by default | XML on demand) [More Detail](https://develop.opencast.org/docs.html?path=/capture-admin#getRecordingState-6)
* `$recordingId` (string) The ID of a given recording
* `$format` (string) (optional) The output format (json or xml) of the response body. (Default value = 'json')

* Returns an array: `['code' => 200, 'body' => ' {An XML (text) or JSON (Object) representation of the state of the recording with the correct id}]`

## `deleteAgent($name)` 
Remove record of a given capture agent [More Detail](https://develop.opencast.org/docs.html?path=/capture-admin#getRecordingState-6)
* `$recordingId` (string) The ID of a given recording
* `$format` (string) (optional) The output format (json or xml) of the response body. (Default value = 'json')

* Returns an array: `['code' => 200, 'body' => ' {An XML (text) or JSON (Object) representation of the state of the recording with the correct id}]`