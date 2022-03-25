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

