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
