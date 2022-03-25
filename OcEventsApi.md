This class is responsible to perform all REST API calls to the `/api/events` endpoint.

# Namespace
It is accessible under `OpencastApi\Rest` namespace.

# How to use
1. In `OpencastApi\OpenCast` as its property with [OpenCast properties naming convention](https://github.com/elan-ev/opencast-php-library#opencast-class-properties):
```php
use OpencastApi\OpenCast;
$opencastApi = new OpenCast($config);
$ocEventsApi = $opencastApi->eventsApi;
...
```
2. Direct instantiation:
```php
use OpencastApi\Rest\OcRestClient;
use OpencastApi\Rest\OcEventsApi;
$ocRestClient = new OcRestClient($config);
$ocEventsApi = new OcEventsApi($ocRestClient);
...
```
# Functions
All the public functions to consume this class are listed below:

### `getAll($params = [])` 
Returns the list of events. [More Detail](https://docs.opencast.org/develop/developer/#api/events-api/#get-apievents)
* `$params` is an optional array that could contain the following:
```php
[
     'sign' => (boolean) {Whether public distribution urls should be signed.},
     'withacl' => (boolean) {Whether the acl metadata should be included in the response.},
     'withmetadata' => (boolean) {Whether the metadata catalogs should be included in the response. },
     'withscheduling' => (boolean) {Whether the scheduling information should be included in the response. (version 1.1.0 and higher)},
     'withpublications' => (boolean) {Whether the publication ids and urls should be included in the response.},
     'onlyWithWriteAccess' => (boolean) {Whether only to get the events to which we have write access.},
     'sort' => (array) {an assiciative array for sorting e.g. ['title' => 'DESC']},
     'limit' => (int) {the maximum number of results to return},
     'offset' => (int) {the index of the first result to return},
     'filter' => (array) {an assiciative array for filtering e.g. ['is_part_of' => '{series id}']},
]
```
* Returns an array as result: `['code' => 200, 'body' => 'A (potentially empty) array list of events is returned.']`

## `getBySeries($seriesId, $params = [])` 
Returns a list of events for specified series. [More Detail](https://docs.opencast.org/develop/developer/#api/events-api/#get-apievents)
* `$seriesId` the identifier for a series
* `$params` is an optional array that could contain the following:
```php
[
     'sign' => (boolean) {Whether public distribution urls should be signed.},
     'withacl' => (boolean) {Whether the acl metadata should be included in the response.},
     'withmetadata' => (boolean) {Whether the metadata catalogs should be included in the response. },
     'withscheduling' => (boolean) {Whether the scheduling information should be included in the response. (version 1.1.0 and higher)},
     'withpublications' => (boolean) {Whether the publication ids and urls should be included in the response.},
     'onlyWithWriteAccess' => (boolean) {Whether only to get the events to which we have write access.},
     'sort' => (array) {an assiciative array for sorting e.g. ['title' => 'DESC']},
     'limit' => (int) {the maximum number of results to return},
     'offset' => (int) {the index of the first result to return},
     'filter' => (array) {an assiciative array for filtering e.g. ['is_part_of' => '{series id}']},
]
```
* Returns an array as result: `['code' => 200, 'body' => 'A (potentially empty) array list of events in a series is returned.']`

## `get($eventId, $params = [])`
Returns a single event. [More Detail](https://docs.opencast.org/develop/developer/#api/events-api/#get-apieventsevent_id)
* `$eventId` the identifier of the event.
* `$params` is an optional array that could contain the following:
```php
[
    'sign' => (boolean) {Whether public distribution urls should be signed.},
    'withacl' => (boolean) {Whether the acl metadata should be included in the response.},
    'withmetadata' => (boolean) {Whether the metadata catalogs should be included in the response. },
    'withscheduling' => (boolean) {Whether the scheduling information should be included in the response. (version 1.1.0 and higher)},
    'withpublications' => (boolean) {Whether the publication ids and urls should be included in the response.}
]
```
* Returns an array as result: `['code' => 200, 'body' => 'The event (Object)']`

## `create($acls, $metadata, $processing, $scheduling = '', $presenterFile = null, $presentationFile = null, $audioFile = null)`
Creates an event. [More Detail](https://docs.opencast.org/develop/developer/#api/events-api/#post-apievents)
* `$acls` (string|array) A collection of roles with their possible action.
* `$metadata` (string|array) Event metadata
* `$processing` (string|array) Processing instructions task configuration
* `$scheduling` (string|array) (optional) Scheduling information (version 1.1.0 and higher)
* `$presenterFile` (file) (optional) Presenter movie track
* `$presentationFile` (file) (optional) Presentation movie track
* `$audioFile` (file) (optional) Audio track

* Returns an array as result: `['code' => 201, 'body' => '{A new event is created and its identifier is returned}', 'location' => '{the url of new event'}]`

## `update($eventId, $acls = '', $metadata = '', $processing = '', $scheduling = '', $presenterFile = null, $presentationFile = null, $audioFile = null)`
Updates an event. [More Detail](https://docs.opencast.org/develop/developer/#api/events-api/#post-apieventsevent_id)
* `$eventId` (string) the event identifier.
* `$acls` (string|array) (optional) A collection of roles with their possible action.
* `$metadata` (string|array) (optional) Event metadata
* `$processing` (string|array) (optional) Processing instructions task configuration
* `$scheduling` (string|array) (optional) Scheduling information (version 1.1.0 and higher)
* `$presenterFile` (file) (optional) Presenter movie track
* `$presentationFile` (file) (optional) Presentation movie track
* `$audioFile` (file) (optional) Audio track

* Returns an array as result: `['code' => 204, 'reason' => 'NO CONTENT'] {The event has been updated}`


## `delete($eventId)`
Retracts possible publications and deletes an event. [More Detail](https://docs.opencast.org/develop/developer/#api/events-api/#delete-apieventsevent_id)
* `$eventId` (string) the event identifier.

* Returns an array as result: `['code' => 204, 'reason' => 'NO CONTENT'] (The event has been deleted)`


## `getAcl($eventId)`
Returns an event's access policy. [More Detail](https://docs.opencast.org/develop/developer/#api/events-api/#get-apieventsevent_idacl)
* `$eventId` (string) the event identifier.

* Returns an array as result: `['code' => 200, 'body' => '{The access control list for the specified event (Object)}']`


## `updateAcl($eventId, $acl)`
Returns an event's access policy. [More Detail](https://docs.opencast.org/develop/developer/#api/events-api/#put-apieventsevent_idacl)
* `$eventId` (string) the event identifier.
* `$acl` (string|array) Access policy.

* Returns an array as result: `['code' => 204, 'reason' => 'NO CONTENT'] (The access control list for the specified event is updated)`


## `emptyAcl($eventId)`
Removes all ACLs for the event. Basically it is an `updateAcl` call but with an empty acl list array [More Detail](https://docs.opencast.org/develop/developer/#api/events-api/#put-apieventsevent_idacl)
* `$eventId` (string) the event identifier.

* Returns an array as result: `['code' => 204, 'reason' => 'NO CONTENT'] (The access control list for the specified event is updated)`

## `addSinlgeAcl($eventId, $action, $role)`
Grants permission to execute action on the specified event to any user with role role. [More Detail](https://docs.opencast.org/develop/developer/#api/events-api/#post-apieventsevent_idaclaction)
* `$eventId` (string) the event identifier.
* `$action` (string) The action that is allowed to be executed.
* `$role` (string) The role that is granted permission.

* Returns an array as result: `['code' => 204, 'reason' => 'NO CONTENT'] (The permission has been created in the access control list of the specified event)`

## `deleteSingleAcl($eventId, $action, $role)`
Revokes permission to execute action on the specified event from any user with specified role. [More Detail](https://docs.opencast.org/develop/developer/#api/events-api/#delete-apieventsevent_idaclactionrole)
* `$eventId` (string) the event identifier.
* `$action` (string) The action that is no longer allowed to be executed.
* `$role` (string) The role that is no longer granted permission.

* Returns an array as result: `['code' => 204, 'reason' => 'NO CONTENT'] (The permission has been revoked from the access control list of the specified event)`


## `getMedia($eventId)`
Returns the complete set of media tracks. [More Detail](https://docs.opencast.org/develop/developer/#api/events-api/#get-apieventsevent_idmedia)
* `$eventId` (string) the event identifier.

* Returns an array as result: `['code' => 200, 'body' => '{The list of media tracks is returned}']`


## `getMetadata($eventId, $type = '')`
Returns the event's metadata (if type is defined of the specified type). [More Detail](https://docs.opencast.org/develop/developer/#api/events-api/#get-apieventsevent_idmetadata)
* `$eventId` (string) the event identifier.
* `$type` (string) (optional) The type of metadata to get.

* Returns an array as result: `['code' => 200, 'body' => '{The metadata collection (array)}']`

## `updateMetadata($eventId, $type, $metadata)`
Update the metadata with the matching type of the specified event.. [More Detail](https://docs.opencast.org/develop/developer/#api/events-api/#put-apieventsevent_idmetadata)
* `$eventId` (string) the event identifier.
* `$type` (string) The type of metadata to update.
* `$metadata` (string|array) Event metadata.

* Returns an array as result: `['code' => 200, 'reason' => 'OK'] (The metadata of the given namespace has been updated)`