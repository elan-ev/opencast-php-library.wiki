# Introduction
This page contains all class definitions related to API Endpoint knows as `/api/*`.
All classes under this endpoint are named using [class naming convention](https://github.com/elan-ev/opencast-php-library#classes), it means that the class name must consist of `Oc[endpoit name]Api` with `Api` at the end to define its category!

# Namespace:
`namespace OpencastApi\Rest;`

# Table of content
* [`OcEventsApi`](https://github.com/elan-ev/opencast-php-library#classes)

# How to access this Endpoint class:
1. In `OpencastApi\OpenCast` as its property:
```php
use OpencastApi\OpenCast;
$opencastApi = new OpenCast($config);
$ocEventsApi = $opencastApi->eventsApi;
...
```
1. Direct instantiation:
```php
use OpencastApi\Rest;
$opencastApi = new OpenCast($config);
$ocEventsApi = $opencastApi->eventsApi;
...
```