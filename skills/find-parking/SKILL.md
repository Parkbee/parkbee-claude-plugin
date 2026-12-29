---
name: find-parking
description: Find, compare and book parking at ParkBee locations. Use when someone wants to park a car near an address, station, venue or event, asks what parking costs for certain times, asks whether their car fits at a ParkBee location, or asks about a ParkBee booking.
---

# Find parking with ParkBee

Use the tools of the ParkBee connector. Give only locations, prices and free spaces that the tools returned.

## 1. Get the place and the times

You need where the person is going, when they arrive and when they leave.

- Ask for what is missing in one question. A price is only right for exact times, so do not guess the end time.
- For an event, the stay starts before the event and ends after it. Propose times and let the person confirm them.
- If a place name fits more than one city, ask which one.
- Write times in ISO 8601 with the UTC offset of the place on that date. Amsterdam and Brussels are `+01:00` in winter and `+02:00` in summer.

## 2. Search

Call `search_parking` with the coordinates of the destination, the arrival and the departure.

- `offer.price.amount` is the total for the whole stay in cents: `1630` with currency `EUR` is €16.30.
- Say that the service fee is included only when `service_fee_included` is true.
- If there are no results, search once more with a larger `radiusKm` (the default is 3, the most is 50). If there is still nothing, say so and suggest other times.

## 3. Help the person choose

The connector can show the results in a card. Do not repeat the whole list then. Name the best one or two for what the person asked, and say why:

- **Cheapest:** the lowest total.
- **Nearest:** compare the coordinates with the destination. This is a straight line, not a walking route, so say "about".

## 4. Check that it fits

Before the person decides, call `get_location` for the location they prefer and mention only what matters:

- `max_height_m` and `max_width_m`, when they are given. Ask about the car if it is a van, has a roof box or could be too high.
- `narrow_entry` and `narrow_spots`, when true.
- What they asked for, such as `ev_charging` or `wheelchair_accessible`.
- `opening_hours`, if they arrive or leave early or late.
- `cancellation_window_minutes`: how long before arrival they can still cancel.

Amounts under `parkbee.pricing` are in euros, not cents.

## 5. Book

Call `book_parking` only after the person agreed to the location, the times and the total price. Pass that price as `expected_total`, in cents.

Then give the person the `continue_url` from the answer. They check and pay on parkbee.com. Never ask for payment details in the chat.

- `complete_on_website`: nothing is booked or held yet. The person books on that page.
- `payment_required`: the space is held until `expires_at`, and the booking is confirmed after payment.
- If the answer asks for a licence plate or an e-mail address, ask the person for it and call again.
- If the price changed, show the new total and ask again before you continue.

## 6. After booking

If the person says they paid, or asks about a booking you made here, call `get_booking` with its id. It is paid only when the status is `completed`. Do not book the same stay a second time.

For a refund, a problem on site or a booking made elsewhere, send the person to support@parkbee.com.
