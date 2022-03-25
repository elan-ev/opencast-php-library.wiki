This class is responsible to perform all REST API calls to the `/api/series` endpoint.

# Namespace
It is accessible under `OpencastApi\Rest` namespace.

# How to use
1. In `OpencastApi\OpenCast` as its property with [OpenCast properties naming convention](https://github.com/elan-ev/opencast-php-library#opencast-class-properties):
```php
use OpencastApi\OpenCast;
$opencastApi = new OpenCast($config);
$ocSeriesApi = $opencastApi->seriesApi;
...
```
2. Direct instantiation:
```php
use OpencastApi\Rest\OcRestClient;
use OpencastApi\Rest\OcSeriesApi;
$ocRestClient = new OcRestClient($config);
$ocSeriesApi = new OcSeriesApi($ocRestClient);
...
```
# Functions
Consumable functions are listed below:
