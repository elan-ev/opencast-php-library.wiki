# Introduction
This page contains all class definitions related to API Endpoint knows as `/api/*`.
All classes under this endpoint are named using [class naming convention](https://github.com/elan-ev/opencast-php-library#classes), it means that the class name must consist of `Oc[endpoit name]Api` with `Api` at the end to define its category!

## Namespace:
`namespace OpencastApi\Rest;`

## How to access
1. In `OpencastApi\OpenCast` as its property:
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

### Table of content
* [`OcEventsApi`](https://github.com/elan-ev/opencast-php-library/wiki/API-Endpoints#OcEventsApi)
* [`OcSeriesApi`](https://github.com/elan-ev/opencast-php-library/wiki/API-Endpoints#OcSeriesApi)
* [`OcWorkflowsApi`](https://github.com/elan-ev/opencast-php-library/wiki/API-Endpoints#OcWorkflowsApi)
* [`OcGroupsApi`](https://github.com/elan-ev/opencast-php-library/wiki/API-Endpoints#OcGroupsApi)
* [`OcStatisticsApi`](https://github.com/elan-ev/opencast-php-library/wiki/API-Endpoints#OcStatisticsApi)
* [`OcSecurityApi`](https://github.com/elan-ev/opencast-php-library/wiki/API-Endpoints#OcSecurityApi)
* [`OcBaseApi`](https://github.com/elan-ev/opencast-php-library/wiki/API-Endpoints#OcBaseApi)
* [`OcAgentsApi`](https://github.com/elan-ev/opencast-php-library/wiki/API-Endpoints#OcAgentsApi)
