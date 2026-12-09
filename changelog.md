---
title: "Changelog"
layout: default
permalink: /changelog/
description: Changes and additions to the Makeplans API, newest first.
---

## 2026-12-09

**Added booking form settings, event attributes and error codes to the public API**

- `GET /client` returns `require_terms_acceptance`, `verification_method` and `form_fields`. `form_fields` lists the fields of the booking form of the account, each with `required`. See [booking form fields](/guide/public-and-private-api/#booking-form-fields).
- Services include `has_day_booking`, and `form_fields` when the service has its own booking form.
- The service lists now include `booking_capacity`, `booking_minimum` and `max_slots`. Before they were only returned by `GET /services/{service_id}`.
- A booking that is not valid returns `details` with a code for each error, for example `fully_booked`. See [make a booking](/endpoints/bookings/#make-a-booking).
- Events include `price`, `booking_minimum`, `booking_capacity` and `bookable`. `bookable` is false when the event is full, or when the booking period of the event has ended or not started. See the [public endpoints](/guide/public-and-private-api/#public-endpoints).

**Added `details` to errors when adding a booking**

`POST /bookings` in the private API also returns `details` with a code for each error when the booking is not valid. The messages by attribute are not changed. If your application shows all values of the error response as messages, exclude `details`.

## 2026-12-08

**Added account, service description and subcategories to the public API**

- `GET /client` returns `name`, `currency`, `time_zone`, `locale` and `country_code` of the account. Use `currency` to format the `price` of a service.
- Services include `description`.
- `GET /categories?parent_id={category_id}` returns the subcategories of a category. Without `parent_id` the root categories are returned, as before.

See the [public endpoints](/guide/public-and-private-api/#public-endpoints).

**Added filters to the subscriptions list**

`GET /subscriptions` can now be filtered with `service_id` and `redeemable=true`. With `redeemable=true` only subscriptions where the status is active and the current period has not ended are returned. See the example of how to [check if a customer has an active subscription](/examples/private-api/#check-if-a-customer-has-an-active-subscription).

## 2026-11-23

**Bookings can be completed with the public API**

A website can now make a complete booking with the public API:

- `PUT /bookings/{id}/verify` returns the booking as JSON, or `400` with an error for a wrong code or an expired booking.
- `POST /bookings` returns `token`, and `verification_code` when the account does not require verification.
- `GET /bookings/{id}?token={token}` returns the booking as JSON.
- The verify response includes `payment_url` when the booking has the state `awaiting_payment`.
- Slots include `price` when the service has price rules.
- The `Access-Control-Allow-Origin` header now contains only the origin of the embed URL, so an embed URL with a path works.

See [bookings in the public API](/endpoints/bookings/#public-api) and the [public booking site example](/examples/public-booking-site/).

## 2026-11-20

**Added price rules to services**

Services now include `price_rules`: prices at given weekdays and times. Each slot of a booking gets the price of the rule that covers its start time. Outside all rules the standard `price` applies. Rules can be added, changed and removed with `price_rules_attributes` when you create or update a service. See [price rules](/endpoints/services/#price-rules).

## 2026-10-29

**Added workload points to services and resources**

Services now include `workload_points` and resources include `max_workload_points`. Public bookings and booking site slots respect the daily maximum on the resource. Bookings created with the private API are not limited.

## 2026-10-09

**Added passes and subscriptions endpoints**

- `GET /passes` and `GET /passes/{id}` - list and show passes sold to customers.
- `GET /subscriptions` and `GET /subscriptions/{id}` - list and show subscriptions sold to customers.

Both lists can be filtered with `person_id`. Order line items now include `pass_id` and `subscription_id`.

## 2026-09-30

**Reduced the output of the public API and the room display endpoint**

The public API no longer returns internal fields. For example, people no longer include `notes`, `external_id`, `custom_data` or `blocked`, bookings no longer include audit and payment fields, and services no longer include `active`, `description` or notification texts. The room display endpoint returns only the fields a display uses, and `person` contains only `id` and `name`. The private API output is unchanged.

## 2026-09-29

**Documented the room display endpoint**

`GET /api/v1/bookings/room_display/events` returns today's and future bookings and events for a single resource, authenticated with a pairing code instead of an API-Key. Use it to build a custom room display. See the new [room display guide](/guide/room-display/).

## 2026-09-17

**Added booking ratings**

Bookings now include `rating` (Integer, only for output). The value is between 1 and the top of the rating scale set on the account.

## 2026-09-15

**Fixed categories responses**

`PUT /categories/{id}` and failed `POST /categories` returned 406 Not Acceptable. They now return the category or the validation errors.

## 2026-09-12

**Added booking site analytics funnel events**

The hosted booking site now emits `view_slots`, `view_available_dates`, `no_availability`, `sign_up`, `login` and `purchase` events when the account has Google Tag Manager or Google Analytics configured. `purchase` carries GA4 standard e-commerce data (`transaction_id`, `value`, `currency`, `items`). `booking_completed` now includes `resource_id` and `resource_title`, and also fires for bookings paid via cart checkout. See the new [booking site analytics guide](/guide/booking-site-analytics/).

## 2026-09-10

**Added custom text for declined bookings**

The declined booking notifications can now be customized like the other booking notifications. `GET /client` and `PUT /client` include `mail_declined` (Liquid text), `mail_declined_subject` and `sms_declined` (Liquid text). Services include `mail_declined` and `sms_declined`.

## 2026-09-02

**Added declined and cancelled booking lists**

- `GET /bookings/declined` - list declined bookings.
- `GET /bookings/cancelled` - list cancelled bookings.

## 2026-08-31

**Fixed event booking window with a single date**

Setting only `first_booking_at` or only `last_booking_at` on an event returned a validation error. Each date can now be set alone.

## 2026-08-26

**Added custom data to the account**

`GET /client` and `PUT /client` now include `custom_data` (key/value object) and `account_form` (Liquid text for custom fields in the administration system).

## 2026-08-22

**Restored pagination metadata headers, renamed `Page-Items` to `page-limit`**

Due to a regression, paginated responses sent no pagination HTTP headers (including `Link`) since 2025-11-28. All headers are now restored with two changes: the `Page-Items` header is renamed to `page-limit`, and the `Link` relation type `prev` is renamed to `previous`. Header names are lowercase (`current-page`, `page-limit`, `total-count`, `total-pages`); as always, header names are case-insensitive. We recommend paginating by following the RFC 8288 `Link` header with `rel="next"` rather than using the metadata headers.

## 2026-08-21

**Added addon, subscription and pass services**

`booking_type` on services now also accepts `addon`, `subscription` and `pass`. Services now include `quota`, `unlimited`, `billing_period`, `renewal_price`, `validity_days` and `linked_service_ids`.

- `GET /services/addons`, `/services/subscriptions` and `/services/passes` - list services by booking type.
- `GET /services/products` now returns all sellable services.

## 2026-08-20

**Removed `POST /people/authenticate`**

The endpoint did not work and is removed.

**Fixed endpoints**

- `GET /services/{id}/availability` now returns JSON.
- The person perishable token send and verify endpoints now work with the private API.
- Creating a gift card without `initial_value` no longer fails. It now defaults to `value`.

**Corrected the webhook event list**

The list now shows `person.updated` instead of `person.modified`, and includes the waitlist events.

## 2026-08-16

**Added website to the account**

`GET /client` and `PUT /client` now include `website`, the URL of your company website.

## 2026-08-15

**Added MCP server**

AI assistants can now use your account through the Model Context Protocol. See the [MCP guide](/guide/mcp/).

## 2026-08-12

**Added waitlist**

Bookings can now have the state `waitlisted`. `PUT /bookings/{id}/promote` promotes a booking from the waitlist. Added the webhook events `booking.waitlisted` and `booking.waitlist_promoted`.

## 2026-08-09

**Changed `GET /bookings/no_status`**

The endpoint now returns past confirmed bookings with a person where the status is not `completed` or `no_show`.

## 2026-05-04

**Added settings to message templates**

Message templates now include `settings` (key/value object).

## 2026-03-28

**Added message templates endpoint**

Added full CRUD for message templates.

**Added missing endpoints**

- `GET /bookings/no_status` - list active bookings with no status set.
- `PUT /bookings/recurring/{collection_id}/cancel` - cancel all occurrences in a recurring collection.
- `GET /services/appointments`, `/services/attendances`, `/services/products`, `/services/gift_cards` - list services by booking type.
- `GET /services/{id}/availability` - get resource availability for a service.
- `GET /resources/opening_hours` - bulk opening hours for all resources.
- `PUT /people/{id}/block` and `PUT /people/{id}/unblock` - block/unblock a person.
- `POST /people/authenticate` - authenticate a person.

**Added missing attributes**

- Booking: `paid_amount`, `revision_count`, `created_by`, `updated_by`, `external_url`, `external_host_url`, `booked_by_person_id`, `verification_method`, `location_url`, `location_host_url`.
- Service: `next_interval`, `mail_modification`, `mail_awaiting_confirmation`, `mail_cancellation`, `sms_modification`, `sms_awaiting_confirmation`, `sms_cancellation`, `payment_required`, `allow_invoice`, `booking_minimum`, `terms`, `priority_strategy`, `availability_type`, `priority_value`.
- Event: `first_booking_at`, `last_booking_at`, `availability`, `nr_of_attendances`.
- Person: `blocked`, `locale`, `opt_in_marketing`.
- Resource: `custom_data`.
- Provider: `priority_value`.
- Category: `priority_value`.

**Removed stale attribute**

- Booking: removed `google_order_number` (not present in API output).

## 2026-03-27

**Added orders endpoint**

Added order endpoint.

**Added gift cards endpoint**

Added gift card endpoint.

## 2025-01-17

**Added coupons**

Added coupon endpoint.

**Added booking type to booking**

Booking object now includes booking_type to indicate whether the booking is `appointment` or `attendance`.

## 2024-09-05

**Date parsing changes**

Previously date formats `DD.MM.YY HH:mm` and `YYYY-MM-DDTHH:mm` would be parsed in time zone UTC due to a bug in our parser. This is now parsed in local time.

If you have specified ISO8601 without `T` separator or with seconds it would have been parsed as local time.

While these date formats are assumingly common we have not found any indication of usage among API clients. So while this is a breaking change we consider this to be a safe breaking change.

## 2024-07-14

**Added client endpoint**

Added client endpoint.

**Added partner API**

Added a basic partner API. Please contact us for credentials and info.

## 2024-07-11

**Added webhook endpoint**

Added webhook endpoint.

## 2024-02-29

**Booking status**

Added booking status endpoint.

## 2024-01-22

**Expandable objects**

The booking endpoint can now expand related objects such as resource and service using the `extended` parameter.

**Webhook version 2**

The output of webhook payload has changed. Old attributes are still included but it is recommended to migrate.

## 2023-12-25

**New webhook events**

* `person.deleted`
* `person.updated`

**New query parameter for people**

Added `since` param for people endpoint to get modified people after specified date.

**Undelete person**

Added endpoints for listing deleted people and to undelete a person.

## 2023-10-27

**Child/parent bookings**

It is now possible to specify bookings for children and to list children of a person.

## 2022-10-13

**New webhook events**

* `message.processed`

## 2022-08-25

**Filter bookings by status**

Bookings can now be filtered by status.

## 2022-07-28

**Deprecated service booking_type_id in favor of booking_type**

Attribute `booking_type` can be `appointment` or `attendance`. Previously `booking_type_id` was an integer indicating the type.

## 2021-05-31

**Decreased timeout for webhooks**

Previously the timeout for webhook requests was 60 seconds. This is now decreased to 10 seconds.

**Decreased retries for webhooks**

Previously we retried 20 times for failed webhooks. This is now changed to 5 retries.

## 2021-05-16

**Added national_id_no and multiple column search for people**

Search can now be done on multiple columns by specifying for example both email and phone number.

## 2021-03-29

JSON is now the default returned content type in the API. No need to specify it in http-header or in URL.

## 2021-03-23

**Added available dates endpoint**

List dates with available slots for a service.

## 2021-02-21

**Added wildcard triggers for webhooks**

You can now add wildcard entries when events are triggered. Example: `*` or `booking.*`.

## 2021-02-03

**Deprecate XML support**

*BREAKING CHANGE*

JSON is our only God now.

**Change client error response from 403 to 400**

*BREAKING CHANGE*

All errors based on client request input will now return a 400 Bad Request status code instead of 403 Forbidden.

**Lack of authorization now returns 403**

Currently you have full access with the API-key but if we support permission levels for API usage as we do with normal users you will receive a 403 status code when you are authenticated but lack permissions.

## 2021-01-18

**Added RFC-8288 pagination**

Paginated responses now uses RFC-8288 `Link` HTTP header. There is also metadata in HTTP headers: `Current-Page`, `Page-Items`, `Total-Count`, `Total-Pages`.

## 2020-11-23

**Removed booking agenda listing from documentation**

By mistake this was included in the documentation, it was never implemented.

Endpoints affected:
GET `/bookings/agenda/`

## 2020-09-09

**Added title to booking**

You can now set a title for a booking. In the GUI it is only displayed for bookings saved as occupied (without person_id).

## 2020-06-03

**Added HTTP Bearer token authentication**

The default authentication method is now using API-key as a token with Authorization Bearer header.

**Added signature for verifying webhook payload**

Webhooks now include a `X-MakePlans-Signature` header which you can use to verify the request body with.

## 2020-05-14

**Added delete all occurrences endpoint**

Added endpoint for deleting all occurrences of recurring bookings.

## 2020-03-13

**New webhook events**

Added the following webhooks events:

* booking.verified

**Fixed message sending bug**

*BREAKING CHANGE*

Fixed a parsing bug which caused certain boolean json values to be ignored when set to false. This applied to parameters for specifying message sending when creating a booking, such as `notification_send_email`. Using a string value of 'false' worked but not the boolean value false. This will be a breaking change if you sent these parameters as boolean false using JSON.

Endpoints affected:
POST `/bookings/*`
PUT `/bookings/*`
DELETE `/bookings/*`

## 2020-03-12

**Added phone_number to booking person**

`phone_number` is now included with person in a booking listing.


## 2019-12-11

**New webhook events**

Added the following webhook events:

* booking.declined
* booking.modified

## 2019-11-26

**Modified booking cancellation webhook event**

*BREAKING CHANGE*

Removing a booking would previously trigger `booking.cancelled` webhook event. This has now been changed to `booking.deleted`.

A cancellation would still trigger `booking.cancelled`. This means that to monitor deleted bookings you should subscribe to both `booking.cancelled` and `booking.deleted`. In most cases a booking will be cancelled, but in some cases it will be removed.

## 2019-03-21

**Added list users endpoint**

Added endpoint for listing users with access to client.

**Added add_messages to create booking**

*INVITE-ONLY BETA FUNCTIONALITY*

Can specify whether messages are generated from message templates.

## 2018-11-15

**Added delete person endpoint**

Added endpoint for deleting a person.

## 2017-12-30

**Added merge people endpoint**

Added endpoint for merging two people.

## 2017-12-28

**Default order of returned bookings and events**

The default order used to be reverse chronological, this has now changed to chronological. So the oldest entry will now be the first item returned.

To use the old default please specify order using `order=booked_from_desc` for bookings and `order=starts_at_desc` for events.

Endpoints affected:
GET `/bookings/`
GET `/events/` and other similar listing endpoints for bookings and events.


## 2017-08-10

**Maximum limit for recurring occurrences**

Previously there was a limit of 366 occurrences when creating recurring bookings or events. When going above this limit no detailed error message was returned. We now return a detailed error message on the `collection_id` attribute. In addition we have increased the maximum limit of occurrences to 731.

## 2017-07-05

**Verification method attribute requirement for existing person**

*BREAKING CHANGE*

When verification is required the attribute of the verification method is required to complete a booking with `confirm=false`. So if SMS verification is used then `phone_number` is a required field for `person_attributes`. This now also applies when specifying a `person_id`, so a person without a phone number will not be able to initiate the verification process.

In general it is advisable to only specify `person_id` when you have authenticated this person. In all other cases you should supply `person_attributes` so Makeplans can match and verify the person using the supplied values.

Endpoint affected: POST `/bookings/?confirm=false`

**Valid phone number required when verifying a booking**

*BREAKING CHANGE*

When SMS verification is used the supplied `phone_number` (either using `person_attributes` or the value from an existing person) is now validated to ensure it is a proper phone number. Currently any phone number can be specified but in the future only mobile phone numbers will be allowed since an SMS will be sent to the phone number.

Endpoint affected: POST `/bookings/?confirm=false`

**Public booking will not check for verification method attributes**

*BREAKING CHANGE*

Previously specifying `public_booking=true` would validate required verification method attribute (such as `phone_number`). From now on this validation is only performed when verification is requested by specifying `confirm=false`.

Endpoint affected: POST `/bookings/?public_booking=true`

**Removed `base` error for person errors when creating new booking**

*BREAKING CHANGE*

`base` is no longer returned when there is an error with the person supplied with a new booking. Instead the `person` attribute now contains information about errors related to the person. In addition detailed errors are returned in `person_attributes`.

Endpoint affected: POST `/bookings/`

Previously:
```json
{
  "base": [
    "Person errors"
  ]
}
```

Now:
```json
{
  "person": [
    "is invalid"
  ],
  "person_attributes": {
    "email": [
      "cannot be empty"
    ]
  }
}
```
