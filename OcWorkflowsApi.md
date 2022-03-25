This class is responsible to perform all REST API calls to the `/api/workflows` endpoint.

# Namespace
It is accessible under `OpencastApi\Rest` namespace.

# Version
This endpoint is available for API Version **1.1.0 or greater**, therefore, it throws an Exception upon direct class instantiation, or it won't be defined as property in `OpencastApi\OpenCast` class when api version is incompatible!

# How to use
1. In `OpencastApi\OpenCast` as its property with [OpenCast properties naming convention](https://github.com/elan-ev/opencast-php-library#opencast-class-properties):
```php
use OpencastApi\OpenCast;
$opencastApi = new OpenCast($config);
$ocWorkflowsApi = $opencastApi->workflowsApi;
...
```
2. Direct instantiation:
```php
use OpencastApi\Rest\OcRestClient;
use OpencastApi\Rest\OcSeriesApi;
$ocRestClient = new OcRestClient($config);
$ocWorkflowsApi = new OcWorkflowsApi($ocRestClient);
...
```
# Functions
Consumable functions are listed below:

## `getAll($params = [])` 
Returns a list of workflow instances. [More Detail](https://docs.opencast.org/develop/developer/#api/workflow-api/#get-apiworkflows)
* `$params` is an optional array that could contain the following:
```php
[
    'withoperations' => '{Whether the workflow operations should be included in the response}',
    'withconfiguration' => '{Whether the workflow configuration should be included in the response}',
    'sort' => '{an assiciative array for sorting e.g. ['event_identifier' => 'DESC']}',
    'limit' => '{the maximum number of results to return}',
    'offset' => '{the index of the first result to return}',
    'filter' => '{an assiciative array for filtering e.g. ['state' => '{Workflow instances that are in this state}']}',
]
```
* Returns an array: `['code' => 200, 'body' => '{A (potentially empty) list of workflow instances}']`