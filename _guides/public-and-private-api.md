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
  <tr><td>GET /client</td><td>Get the account. Attributes: name, currency, time_zone, locale, country_code, require_terms_acceptance, verification_method, form_fields. Use <code>currency</code> to format prices. See <a href="#account-in-the-public-api">account in the public API</a>.</td></tr>
  <tr><td>GET /services</td><td>List services. Attributes: id, created_at, updated_at, title, description, booking_type, booking_type_id, booking_capacity, booking_minimum, has_day_booking, interval, max_slots, same_day, price, custom_data, linked_service_ids, quota, unlimited, billing_period, billing_period_unit, renewal_price, validity_days, form_fields. <code>interval</code> is in days when <code>has_day_booking</code> is true, otherwise in minutes.</td></tr>
  <tr><td>GET /services/{service_id}</td><td>Get a service.</td></tr>
  <tr><td>GET /services/{service_id}/slots</td><td>List <a href="/endpoints/slots/#public-api">slots</a>.</td></tr>
  <tr><td>GET /services/{service_id}/next_available_date</td><td>See <a href="/endpoints/slots/#next-available-date">next available date</a>.</td></tr>
  <tr><td>GET /services/{service_id}/available_dates</td><td>See <a href="/endpoints/slots/#available-dates">available dates</a>.</td></tr>
  <tr><td>GET /services/{service_id}/providers</td><td>List the resources that offer the service. Attributes: id, resource_id, resource (id, title).</td></tr>
  <tr><td>GET /services/{service_id}/events</td><td>List upcoming events of the service.</td></tr>
  <tr><td>GET /events</td><td>List upcoming events. Attributes: id, created_at, updated_at, title, description, starts_at, ends_at, capacity, availability, nr_of_attendances, price, booking_minimum, booking_capacity, bookable, resource (id, title), service (id, title). <code>price</code> is the price of one place at the event. The price of the service is not used for an event, so null means that the event has no price. <code>booking_minimum</code> and <code>booking_capacity</code> are the limits for <code>count</code> of one booking. <code>bookable</code> is false when the event is full, or when the booking period of the event has ended or not started. <code>availability</code> is 0 when the event is full.</td></tr>
  <tr><td>GET /events/{event_id}</td><td>Get an event.</td></tr>
  <tr><td>GET /resources</td><td>List resources. Attributes: id, created_at, updated_at, title, capacity and opening hours (open_0 to open_6, close_0 to close_6).</td></tr>
  <tr><td>GET /resources/{resource_id}</td><td>Get a resource.</td></tr>
  <tr><td>GET /categories</td><td>List root categories. Attributes: id, created_at, updated_at, title, parent_id.</td></tr>
  <tr><td>GET /categories?parent_id={category_id}</td><td>List the subcategories of a category.</td></tr>
  <tr><td>GET /categories/{category_id}/services</td><td>List the services of a category.</td></tr>
  <tr><td>POST /bookings</td><td>Make a booking. See <a href="/endpoints/bookings/#public-api">bookings in the public API</a>.</td></tr>
  <tr><td>PUT /bookings/{booking_id}/verify</td><td>Verify a booking with the verification code.</td></tr>
  <tr><td>GET /bookings/{booking_id}</td><td>Get a booking with its token.</td></tr>
</table>

Send the `Accept: application/json` header with all requests.

#### Account in the public API

`GET /client` returns the settings that you need to build a booking form.

<table>
  <tr><th>Name</th><th>Type</th><th>Description</th></tr>
  <tr><td>require_terms_acceptance</td><td>Boolean</td><td>If true, `terms_accepted` is required when you make a booking. The terms of the account are available at `/terms` on the booking site.</td></tr>
  <tr><td>verification_method</td><td>String</td><td>How the customer verifies a booking: `email`, `sms`, `no_verification`, `id_porten` or `vipps`. `email` is required for the customer with `email`, and `phonenumber` with `sms`. A booking with `id_porten` or `vipps` must be made on the Makeplans booking site.</td></tr>
  <tr><td>form_fields</td><td>Array</td><td>The fields of the booking form of the account. See [booking form fields](#booking-form-fields).</td></tr>
</table>

#### Booking form fields

`form_fields` lists the fields that the account has in its booking form, in the same order as in the form.

```json
{
  "client": {
    "form_fields": [
      { "name": "name", "object": "person", "custom": false, "type": "text", "label": "Name", "required": true },
      { "name": "email", "object": "person", "custom": false, "type": "email", "label": "Email", "required": true },
      { "name": "level", "object": "booking", "custom": true, "type": "select", "label": "Level", "required": false, "options": ["Beginner", "Expert"] }
    ]
  }
}
```

<table>
  <tr><th>Name</th><th>Type</th><th>Description</th></tr>
  <tr><td>name</td><td>String</td><td>Name of the field. `phone_number` is the same attribute as `phonenumber` of the customer.</td></tr>
  <tr><td>object</td><td>String</td><td>`person` for a field of the customer, `booking` for a field of the booking.</td></tr>
  <tr><td>custom</td><td>Boolean</td><td>True for a custom field. Send the value in `custom_data`.</td></tr>
  <tr><td>type</td><td>String</td><td>`text`, `email`, `tel`, `select`, `checkbox`, `textarea`, `hidden`, `url` or `number`.</td></tr>
  <tr><td>label</td><td>String</td><td>Label of the field. Null for a hidden field.</td></tr>
  <tr><td>required</td><td>Boolean</td><td>True if the customer must fill in the field.</td></tr>
  <tr><td>options</td><td>Array</td><td>Only for a custom field with type `select`. The values, or pairs of label and value.</td></tr>
</table>

Where to send the value of a field when you [make a booking](/endpoints/bookings/#make-a-booking):

<table>
  <tr><th>object</th><th>custom</th><th>Parameter</th></tr>
  <tr><td>person</td><td>false</td><td>`person_attributes[name]`</td></tr>
  <tr><td>person</td><td>true</td><td>`person_attributes[custom_data][name]`</td></tr>
  <tr><td>booking</td><td>false</td><td>`name`, for example `notes`, `count`, `coupon_code` or `terms_accepted`</td></tr>
  <tr><td>booking</td><td>true</td><td>`custom_data[name]`</td></tr>
</table>

* A service can have its own booking form. `form_fields` of the service then has the fields, and replaces the fields of the account. `form_fields` of a service is null when the service uses the booking form of the account.
* The fields `country_code` and `count` have the type `select` without `options`. For `count` use `booking_minimum` and `booking_capacity` of the service.
* A date field, for example `date_of_birth`, has the type `text`.

#### Requests from a website (CORS)

A browser only allows requests from your website to the public API when the address of the website is set as the embed URL on the account. Go to Setup -> Developer -> Embed to set it.

* An account has one embed URL. It must start with `https`.
* Only the origin of the address is used (`https://www.example.com`). Requests from other origins, for example `https://example.com` without `www`, are blocked by the browser with a CORS error.
* Cookies are not sent with requests from another website. The public API therefore does not know a logged-in customer, and each step of a booking is identified by the values in the previous response.
