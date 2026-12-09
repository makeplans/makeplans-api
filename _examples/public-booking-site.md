---
title: "Public Booking Site"
nav_order: 2
description: Examples of building a public booking site with the Makeplans public API using JavaScript.
---

Please familiarise yourself with the [key concepts of the Makeplans API](/guide/getting-started/) first.

The public API requires no authentication so you can call it directly from the browser with JavaScript. The browser sets the `User-Agent` header automatically so you only need to ask for JSON with the `Accept` header.

Please note: cross-origin requests from the browser are only allowed from the website configured as the embed URL on the account. Without it the browser will block the requests with a CORS error. See [requests from a website](/guide/public-and-private-api/#requests-from-a-website-cors).

## List available services

First we want to show a list of available services on the booking site.

<details markdown="1">
<summary>Request</summary>

```javascript
const response = await fetch('https://youraccount.test.makeplans.net/services', {
  headers: { 'Accept': 'application/json' }
});
const services = await response.json();
```
</details>

<details markdown="1">
<summary>Response</summary>

```http
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
```

```json
[
  {
    "service": {
      "id": 16,
      "title": "Body scrub",
      "created_at": "2020-01-24T06:24:16+01:00",
      "updated_at": "2020-01-24T06:25:15+01:00",
      "interval": 45,
      "booking_capacity": 1,
      "max_slots": 1,
      "same_day": false,
      "price": null,
      "booking_minimum": null,
      "booking_type": "appointment",
      "booking_type_id": 1,
      "custom_data": null,
      "quota": null,
      "unlimited": false,
      "billing_period": null,
      "billing_period_unit": null,
      "renewal_price": null,
      "validity_days": null,
      "linked_service_ids": []
    }
  },
  {
    "service": {
      "id": 15,
      "title": "Massage",
      "created_at": "2020-01-24T06:24:16+01:00",
      "updated_at": "2020-01-24T06:25:15+01:00",
      "interval": 60,
      "booking_capacity": 1,
      "max_slots": 1,
      "same_day": false,
      "price": null,
      "booking_minimum": null,
      "booking_type": "appointment",
      "booking_type_id": 1,
      "custom_data": null,
      "quota": null,
      "unlimited": false,
      "billing_period": null,
      "billing_period_unit": null,
      "renewal_price": null,
      "validity_days": null,
      "linked_service_ids": []
    }
  }
]
```
</details>

### Displaying the services

Each item in the response is wrapped in a `service` key. Loop over the response and render each service using an HTML `<template>`:

```html
<ul id="services"></ul>

<template id="service-template">
  <li>
    <button type="button" class="service-title"></button>
  </li>
</template>
```

```javascript
async function loadServices() {
  const response = await fetch('https://youraccount.test.makeplans.net/services', {
    headers: { 'Accept': 'application/json' }
  });
  const services = await response.json();

  const list = document.querySelector('#services');
  const template = document.querySelector('#service-template');

  for (const { service } of services) {
    const item = template.content.cloneNode(true);
    const button = item.querySelector('.service-title');
    button.textContent = service.title;
    button.addEventListener('click', () => loadSlots(service.id));
    list.appendChild(item);
  }
}

loadServices();
```

## Find available timeslots for a service

The user selects 'Massage' so let's get all available timeslots for 'Massage' (service_id 15).

By default this will return timeslots for today, but you can specify the timeframe using from/to parameters.

<details markdown="1">
<summary>Request</summary>

```javascript
const response = await fetch('https://youraccount.test.makeplans.net/services/15/slots', {
  headers: { 'Accept': 'application/json' }
});
const slots = await response.json();
```
</details>

<details markdown="1">
<summary>Response</summary>

```http
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
```

```json
[
  {
    "timestamp": "2020-01-24T09:00:00+01:00",
    "timestamp_end": "2020-01-24T10:00:00+01:00",
    "formatted_timestamp": "Friday, 24 January 2020, 09:00",
    "formatted_timestamp_end": "Friday, 24 January 2020, 10:00",
    "free": 3,
    "available_resources": [
      10,
      11,
      12
    ],
    "maximum_capacity": 3
  },
  {
    "timestamp": "2020-01-24T10:00:00+01:00",
    "timestamp_end": "2020-01-24T11:00:00+01:00",
    "formatted_timestamp": "Friday, 24 January 2020, 10:00",
    "formatted_timestamp_end": "Friday, 24 January 2020, 11:00",
    "free": 3,
    "available_resources": [
      10,
      11,
      12
    ],
    "maximum_capacity": 3
  }
]
```
</details>

### Displaying the timeslots

Unlike the services list the public slots response is a plain array without a wrapping key, and `formatted_timestamp` gives you a ready-to-display time:

```html
<ul id="slots"></ul>

<template id="slot-template">
  <li>
    <button type="button" class="slot-time"></button>
  </li>
</template>
```

```javascript
async function loadSlots(serviceId) {
  const response = await fetch(`https://youraccount.test.makeplans.net/services/${serviceId}/slots`, {
    headers: { 'Accept': 'application/json' }
  });
  const slots = await response.json();

  const list = document.querySelector('#slots');
  const template = document.querySelector('#slot-template');

  list.replaceChildren();
  for (const slot of slots) {
    const item = template.content.cloneNode(true);
    item.querySelector('.slot-time').textContent = slot.formatted_timestamp;
    list.appendChild(item);
  }
}
```

## List services and timeslots on one page

The two examples above combine into a complete page: the services are listed on load, and selecting a service shows its available timeslots.

```html
<h2>Services</h2>
<ul id="services"></ul>

<h2>Available times</h2>
<ul id="slots"></ul>

<template id="service-template">
  <li>
    <button type="button" class="service-title"></button>
  </li>
</template>

<template id="slot-template">
  <li>
    <button type="button" class="slot-time"></button>
  </li>
</template>

<script>
const baseUrl = 'https://youraccount.test.makeplans.net';

async function fetchJson(path) {
  const response = await fetch(baseUrl + path, {
    headers: { 'Accept': 'application/json' }
  });
  return response.json();
}

async function loadServices() {
  const services = await fetchJson('/services');

  const list = document.querySelector('#services');
  const template = document.querySelector('#service-template');

  for (const { service } of services) {
    const item = template.content.cloneNode(true);
    const button = item.querySelector('.service-title');
    button.textContent = service.title;
    button.addEventListener('click', () => loadSlots(service.id));
    list.appendChild(item);
  }
}

async function loadSlots(serviceId) {
  const slots = await fetchJson(`/services/${serviceId}/slots`);

  const list = document.querySelector('#slots');
  const template = document.querySelector('#slot-template');

  list.replaceChildren();
  for (const slot of slots) {
    const item = template.content.cloneNode(true);
    item.querySelector('.slot-time').textContent = slot.formatted_timestamp;
    list.appendChild(item);
  }
}

loadServices();
</script>
```

## Make a booking

The customer selects a timeslot and enters a name and an email address. Create the booking with `timestamp` and `timestamp_end` from the selected slot. Makeplans selects a free resource.

<details markdown="1">
<summary>Request</summary>

```javascript
const response = await fetch('https://youraccount.test.makeplans.net/bookings', {
  method: 'POST',
  headers: { 'Accept': 'application/json', 'Content-Type': 'application/json' },
  body: JSON.stringify({
    booking: {
      service_id: 15,
      booked_from: '2020-01-27T14:00:00+01:00',
      booked_to: '2020-01-27T15:00:00+01:00',
      person_attributes: {
        name: 'Harald',
        email: 'harald@example.org'
      }
    }
  })
});
const result = await response.json();
```
</details>

<details markdown="1">
<summary>Response</summary>

```http
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
```

```json
{
  "booking": {
    "id": 4711,
    "created_at": "2020-01-24T10:12:00+01:00",
    "updated_at": "2020-01-24T10:12:00+01:00",
    "booked_from": "2020-01-27T14:00:00+01:00",
    "booked_to": "2020-01-27T15:00:00+01:00",
    "service_id": 15,
    "resource_id": 10,
    "event_id": null,
    "person_id": 301,
    "expires_at": "2020-01-24T10:42:00+01:00",
    "notes": null,
    "state": "awaiting_verification",
    "count": 1,
    "active": true,
    "booking_type": "appointment",
    "location_url": null,
    "location_host_url": null,
    "person": {
      "id": 301,
      "name": "Harald",
      "email": "harald@example.org",
      ...
    },
    "resource": {
      "id": 10,
      "title": "Room 1"
    },
    "service": {
      "id": 15,
      "title": "Massage"
    },
    "token": "3f2a9c0d5b7e4a1f8c6d2e9b0a4f7c1d5e8b3a6f"
  }
}
```
</details>

The booking now has the state `awaiting_verification` and holds the time until `expires_at`. Keep `id` and `token` for the next steps.

If the time is no longer available the response is `400` with the errors:

```json
{
  "base": ["Not available at selected time."],
  "details": {
    "base": [{ "error": "fully_booked" }]
  }
}
```

`details` has a code for each error. See [make a booking](/endpoints/bookings/#make-a-booking).

## Verify the booking

How the booking is verified depends on the verification method of the account:

* **Code by SMS or email.** The customer receives a code. Ask for the code on your page and send it to Makeplans.
* **Link by email.** The customer opens the link in the email and the booking is verified on the Makeplans booking site. Your page can [check the state](#check-the-state-of-the-booking).
* **No verification.** The response of the booking request includes `verification_code`. Send it to Makeplans immediately.

<details markdown="1">
<summary>Request</summary>

```javascript
const response = await fetch('https://youraccount.test.makeplans.net/bookings/4711/verify', {
  method: 'PUT',
  headers: { 'Accept': 'application/json', 'Content-Type': 'application/json' },
  body: JSON.stringify({ verification_code: '123456' })
});
const result = await response.json();
```
</details>

<details markdown="1">
<summary>Response</summary>

```http
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
```

```json
{
  "booking": {
    "id": 4711,
    "state": "confirmed",
    ...
  }
}
```
</details>

The state is now `confirmed` and Makeplans sends the confirmation to the customer. If an administrator must confirm the booking, the state is `awaiting_confirmation`.

Please note: this example does not cover services that require payment. See [verify a booking in the public API](/endpoints/bookings/#verify-a-booking-in-the-public-api) for `payment_url`.

A wrong code returns `400` with an error description. Let the customer try again.

## Check the state of the booking

Use `id` and `token` to get the booking, for example to see if the customer has verified with the link in the email.

```javascript
const response = await fetch(`https://youraccount.test.makeplans.net/bookings/4711?token=${token}`, {
  headers: { 'Accept': 'application/json' }
});
const { booking } = await response.json();
```

## Putting it all together

This page is a complete booking flow: the customer selects a service and a timeslot, enters a name and an email address, and verifies the booking with the code from Makeplans.

```html
<h2>Services</h2>
<ul id="services"></ul>

<h2>Available times</h2>
<ul id="slots"></ul>

<form id="booking-form" hidden>
  <h2>Your details</h2>
  <p id="selected-time"></p>
  <label>Name <input name="name" required></label>
  <label>Email <input name="email" type="email" required></label>
  <button type="submit">Book</button>
</form>

<form id="verification-form" hidden>
  <h2>Verify your booking</h2>
  <label>Code <input name="verification_code" required></label>
  <button type="submit">Verify</button>
</form>

<p id="message"></p>

<template id="service-template">
  <li><button type="button" class="service-title"></button></li>
</template>

<template id="slot-template">
  <li><button type="button" class="slot-time"></button></li>
</template>

<script>
const baseUrl = 'https://youraccount.test.makeplans.net';
const bookingForm = document.querySelector('#booking-form');
const verificationForm = document.querySelector('#verification-form');
const message = document.querySelector('#message');

let selectedServiceId;
let selectedSlot;
let booking;

async function request(method, path, data) {
  const response = await fetch(baseUrl + path, {
    method: method,
    headers: { 'Accept': 'application/json', 'Content-Type': 'application/json' },
    body: data ? JSON.stringify(data) : undefined
  });
  return { ok: response.ok, data: await response.json() };
}

// Errors are returned by attribute, errors on the customer in person_attributes.
// details has the error codes, not messages.
function errorMessages({ details, ...errors }) {
  return Object.values(errors)
    .flatMap(value => Array.isArray(value) ? value : Object.values(value).flat())
    .join(' ');
}

async function loadServices() {
  const { data: services } = await request('GET', '/services');
  const list = document.querySelector('#services');
  const template = document.querySelector('#service-template');

  for (const { service } of services) {
    const item = template.content.cloneNode(true);
    const button = item.querySelector('.service-title');
    button.textContent = service.title;
    button.addEventListener('click', () => loadSlots(service.id));
    list.appendChild(item);
  }
}

async function loadSlots(serviceId) {
  selectedServiceId = serviceId;
  const { data: slots } = await request('GET', `/services/${serviceId}/slots`);
  const list = document.querySelector('#slots');
  const template = document.querySelector('#slot-template');

  list.replaceChildren();
  for (const slot of slots) {
    const item = template.content.cloneNode(true);
    const button = item.querySelector('.slot-time');
    button.textContent = slot.formatted_timestamp;
    button.addEventListener('click', () => selectSlot(slot));
    list.appendChild(item);
  }
}

function selectSlot(slot) {
  selectedSlot = slot;
  document.querySelector('#selected-time').textContent = slot.formatted_timestamp;
  bookingForm.hidden = false;
}

bookingForm.addEventListener('submit', async (event) => {
  event.preventDefault();
  const form = new FormData(bookingForm);
  const { ok, data } = await request('POST', '/bookings', {
    booking: {
      service_id: selectedServiceId,
      booked_from: selectedSlot.timestamp,
      booked_to: selectedSlot.timestamp_end,
      person_attributes: { name: form.get('name'), email: form.get('email') }
    }
  });

  if (!ok) {
    message.textContent = errorMessages(data);
    return;
  }

  booking = data.booking;
  bookingForm.hidden = true;
  if (booking.verification_code) {
    // The account does not require verification
    verify(booking.verification_code);
  } else {
    message.textContent = 'We have sent you a code. Enter it to verify your booking.';
    verificationForm.hidden = false;
  }
});

verificationForm.addEventListener('submit', (event) => {
  event.preventDefault();
  verify(new FormData(verificationForm).get('verification_code'));
});

async function verify(verificationCode) {
  const { ok, data } = await request('PUT', `/bookings/${booking.id}/verify`, {
    verification_code: verificationCode
  });

  if (!ok) {
    message.textContent = data.error.description;
    return;
  }

  booking = data.booking;
  verificationForm.hidden = true;
  if (booking.state === 'awaiting_confirmation') {
    message.textContent = 'Thank you. We will confirm your booking soon.';
  } else {
    message.textContent = 'Thank you. Your booking is confirmed.';
  }
}

loadServices();
</script>
```

If the account verifies with a link in an email, the customer does not get a code to enter. Hide the code form and [check the state of the booking](#check-the-state-of-the-booking) instead.
