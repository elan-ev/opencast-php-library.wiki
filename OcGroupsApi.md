This class contains all REST API calls to the `/api/groups` endpoint.

# Namespace
It is accessible under `OpencastApi\Rest` namespace.

# How to use
1. In `OpencastApi\OpenCast` as its property with [OpenCast properties naming convention](https://github.com/elan-ev/opencast-php-library#opencast-class-properties):
```php
use OpencastApi\OpenCast;
$opencastApi = new OpenCast($config);
$ocGroupsApi = $opencastApi->groupsApi;
...
```
2. Direct instantiation:
```php
use OpencastApi\Rest\OcRestClient;
use OpencastApi\Rest\OcGroupsApi;
$ocRestClient = new OcRestClient($config);
$ocGroupsApi = new OcGroupsApi($ocRestClient);
...
```
# Functions
Consumable functions are listed below:

## `getAll($params = [])` 
Returns a list of workflow instances. [More Detail](https://docs.opencast.org/develop/developer/#api/workflow-api/#get-apiworkflows)
* `$params` is an optional array that could contain the following:
```php
[
    'sort' => (array) {an assiciative array for sorting e.g. ['name' => 'DESC', 'description' => '', 'role' => '']},
    'limit' => (int) {the maximum number of results to return},
    'offset' => (int) {the index of the first result to return},
    'filter' => (array) {an assiciative array for filtering e.g. ['name' => '{Groups where the name specified in the metadata field match}']},
]
```
* Returns an array: `['code' => 200, 'body' => '{A (potentially empty) list of groups}']`
