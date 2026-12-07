---
title: Public and Private API
nav_order: 2
description: The two Makeplans APIs — the authenticated private API for integrations and the public API for websites — and their base URLs.
---

If you are planning to integrate directly from your application to Makeplans or need to modify information in Makeplans then you must use the private API. This API requires authentication with an API-key and should not be done publicly (on a website).

The public API is useful if you want to present information from Makeplans on your website using JavaScript. Because these operations are done on a public website you can not authenticate using your API-key. With the public API you can fetch a list of services and available timeslots, and a customer can make a booking.

All requests are done over HTTPS. Each object in Makeplans has its own [endpoints](/endpoints/).

## Base API URL

### Private API

The base URL is `https://youraccount.makeplans.com/api/` for production apps and `https://youraccount.test.makeplans.net/api/` for test apps.

#### Versioning

The current version of the API is version 1. The versioning scheme is as follows: `/api/v{version_number}/`. All paths in the rest of the document uses `/api/v1/` as base path.

See the [API changelog](/changelog/) for improvements and changes.

### Public API

The base URL is your account booking site such as `https://youraccount.makeplans.com/`. There is no versioning. Only the latest version of the API is available.

The public API returns fewer attributes than the private API. Except for making a booking, only read-only operations such as list and show are available. If you need to modify any other data please use the private API.

#### Public endpoints

<table>
  <tr><th>Request</th><th>Description</th></tr>
  <tr><td>GET /services</td><td>List services. Attributes: id, created_at, updated_at, title, booking_type, booking_type_id, booking_capacity, booking_minimum, interval, max_slots, same_day, price, custom_data, linked_service_ids, quota, unlimited, billing_period, billing_period_unit, renewal_price, validity_days.</td></tr>
  <tr><td>GET /services/{service_id}</td><td>Get a service.</td></tr>
  <tr><td>GET /services/{service_id}/slots</td><td>List <a href="/endpoints/slots/#public-api">slots</a>.</td></tr>
  <tr><td>GET /services/{service_id}/next_available_date</td><td>See <a href="/endpoints/slots/#next-available-date">next available date</a>.</td></tr>
  <tr><td>GET /services/{service_id}/available_dates</td><td>See <a href="/endpoints/slots/#available-dates">available dates</a>.</td></tr>
  <tr><td>GET /services/{service_id}/providers</td><td>List the resources that offer the service. Attributes: id, resource_id, resource (id, title).</td></tr>
  <tr><td>GET /services/{service_id}/events</td><td>List upcoming events of the service.</td></tr>
  <tr><td>GET /events</td><td>List upcoming events. Attributes: id, created_at, updated_at, title, description, starts_at, ends_at, capacity, availability, nr_of_attendances, resource (id, title), service (id, title).</td></tr>
  <tr><td>GET /events/{event_id}</td><td>Get an event.</td></tr>
  <tr><td>GET /resources</td><td>List resources. Attributes: id, created_at, updated_at, title, capacity and opening hours (open_0 to open_6, close_0 to close_6).</td></tr>
  <tr><td>GET /resources/{resource_id}</td><td>Get a resource.</td></tr>
  <tr><td>GET /categories</td><td>List categories. Attributes: id, created_at, updated_at, title, parent_id.</td></tr>
  <tr><td>GET /categories/{category_id}/services</td><td>List the services of a category.</td></tr>
  <tr><td>POST /bookings</td><td>Make a booking. See <a href="/endpoints/bookings/#public-api">bookings in the public API</a>.</td></tr>
  <tr><td>PUT /bookings/{booking_id}/verify</td><td>Verify a booking with the verification code.</td></tr>
  <tr><td>GET /bookings/{booking_id}</td><td>Get a booking with its token.</td></tr>
</table>

Send the `Accept: application/json` header with all requests.

#### Requests from a website (CORS)

A browser only allows requests from your website to the public API when the address of the website is set as the embed URL on the account. Go to Setup -> Developer -> Embed to set it.

* An account has one embed URL. It must start with `https`.
* Only the origin of the address is used (`https://www.example.com`). Requests from other origins, for example `https://example.com` without `www`, are blocked by the browser with a CORS error.
* Cookies are not sent with requests from another website. The public API therefore does not know a logged-in customer, and each step of a booking is identified by the values in the previous response.
