---
title: Slots
nav_order: 1
description: API reference for the Makeplans slots endpoint — available times computed from resources, services and opening hours.
---

Slots are not physical objects in Makeplans. It is a virtual representation of available times based on attributes from resources and services as well as various settings. So if a resource is open 8am to 4pm and selected service has interval of 60 minutes, slots will return an array of all time intervals (8am-9am, 9am-10am etc.) and indicate which resources are available.

Slots are meant for listing available times on the Makeplans booking page. You can however make bookings at any time and with any length - as long as the resource is available of course.

## Attributes

<table>
  <tr><th>Name</th><th>Type</th><th>Description</th></tr>
  <tr><td>timestamp</td><td>Datetime</td><td>Start</td></tr>
  <tr><td>timestamp_end</td><td>Datetime</td><td>End</td></tr>
  <tr><td>formatted_timestamp</td><td>String</td><td>Localised human readable format</td></tr>
  <tr><td>formatted_timestamp_end</td><td>String</td><td>Localised human readable format</td></tr>
  <tr><td>free</td><td>Integer</td><td>Free capacity</td></tr>
  <tr><td>available_resources</td><td>Array</td><td>Ids of resources with availability</td></tr>
  <tr><td>maximum_capacity</td><td>Integer</td><td>The maximum capacity of the available resources</td></tr>
</table>

## Listing

`GET /services/{service_id}/slots` will return slots for specified service.

Response

```json
[
  {
    "slot": {
      "timestamp": "2013-03-08T10:00:00+00:00",
      "timestamp_end": "2013-03-08T10:15:00+00:00",
      "formatted_timestamp": "Friday, March  8, 2013, 10:00 AM",
      "formatted_timestamp_end": "Friday, March  8, 2013, 10:15 AM",
      "free": 1,
      "available_resources": [
        1,2
      ],
      "maximum_capacity": 2
    }
  }
]
```

### Query Parameters

<table>
  <tr><th>Name</th><th>Type</th><th>Description</th></tr>
  <tr><td>from</td><td>Date</td><td>Default: today</td></tr>
  <tr><td>to</td><td>Date</td><td>Default: same as from</td></tr>
  <tr><td>selected_resources</td><td>Array</td><td>Default: all active providers.</td></tr>
</table>

Dates in the past are ignored and replaced with today. Slots are only generated for today and future dates.

## Public API

`GET /services/{service_id}/slots` in the [public API](/guide/public-and-private-api/) differs from the private API:

* The response is a plain array. The slots are not wrapped in a `slot` key.
* `selected_resources` is a comma separated list of resource ids, for example `selected_resources=10,11`.
* Only slots that follow the public booking rules of the account are returned.
* Slots with `free` set to 0 are included when the service has a waitlist or is set up to show occupied times.
* Each slot includes `price` when the service has [price rules](/endpoints/services/#price-rules). The value is the price of a booking that starts at that slot. Without price rules the slots have no `price`, use `price` from the service.

<table>
  <tr><th>Name</th><th>Type</th><th>Description</th></tr>
  <tr><td>count</td><td>Integer</td><td>Only return slots with at least this free capacity. Default: `booking_minimum` of the service, or 1.</td></tr>
</table>

Response

```json
[
  {
    "free": 1,
    "available_resources": [
      10
    ],
    "maximum_capacity": 1,
    "timestamp": "2026-11-27T09:00:00+01:00",
    "timestamp_end": "2026-11-27T10:00:00+01:00",
    "formatted_timestamp": "Friday, 27 November 2026, 09:00",
    "formatted_timestamp_end": "Friday, 27 November 2026, 10:00",
    "price": "80.0"
  }
]
```

## Next available date

`GET /services/{service_id}/next_available_date` will return the next available date within 90 days with a free slot.

Response

```json
[
  {
    "available_date": "2016-02-20"
  }
]
```

### Query Parameters

<table>
  <tr><th>Name</th><th>Type</th><th>Description</th></tr>
  <tr><td>from</td><td>Date</td><td>Default: today.</td></tr>
  <tr><td>selected_resources</td><td>Array</td><td>Default: all active providers.</td></tr>
</table>

## Available dates

`GET /services/{service_id}/available_dates` will return the available dates for the rest of the current month.

Response

```json
[
  {
    "available_date": {
      "date": "2021-04-01"
    }
  },
  {
    "available_date": {
      "date": "2021-04-04"
    }
  }
]
```

### Query Parameters

<table>
  <tr><th>Name</th><th>Type</th><th>Description</th></tr>
  <tr><td>from</td><td>Date</td><td>Default: today.</td></tr>
  <tr><td>to</td><td>Date</td><td>Default: rest of the month.</td></tr>
  <tr><td>selected_resources</td><td>Array</td><td>Default: all active providers.</td></tr>
</table>
