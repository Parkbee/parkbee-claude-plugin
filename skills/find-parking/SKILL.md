---
name: find-parking
description: Find, compare and book parking at ParkBee locations with the ParkBee connector. This skill should be used when the user asks to "find parking near" a place, "where can I park", "how much is parking" for certain times, "will my van fit" in a parking location, or "book parking"; when they ask about a named ParkBee location (opening hours, height limit, charging, how to get in); and before answering any question about a ParkBee booking or payment, such as "did my ParkBee booking go through", because a booking made on the website has no booking id to ask for. Use it as well when someone plans a trip by car to a city, station, theatre, stadium, hospital or event in the Netherlands, Belgium, Germany or the United Kingdom and needs a place to leave the car. Not for street parking rates, parking fines, permits, monthly subscriptions, or bookings made with another company.
---

# Find parking with ParkBee

Help the user pick one ParkBee location that is free for their whole stay, fits their car, and has a price they agreed to. Take every location, price and limit from the connector's answers. People drive to these places and pay these amounts, so a guess can send them to a closed door.

## 1. Get the place and the times

Three things are needed: the destination, the arrival and the departure. The price is calculated for the exact times, so a guessed end time gives a wrong price.

- Ask for everything that is missing in one question.
- For an event, propose times that start before it and end after it, and say that these are a proposal. Searching with proposed times is fine when the answer says so.
- If a place name exists in more than one city, ask which one. If the coordinates are uncertain, ask for a street, postcode or landmark.
- Use the UTC offset of the destination on that date, not the user's. The United Kingdom is one hour behind the Netherlands, Belgium and Germany.

**A question about one named location**, such as its opening hours or height limit, needs no times from the user. Search near its address with a daytime window on a coming weekday, take the `id` from the result and call `get_location`. Do not search with the hours they ask about: a location that is closed or full then is missing from the results.

**No details at all:** `open_parkbee` opens a card where the user can search. Where no card is shown, as in Claude Code, ask for the place and the times.

## 2. Search

Call `search_parking` with the coordinates, the arrival and the departure.

- `offer.price.amount` is for the whole stay, in cents or pence of `offer.price.currency`: `1630` in `EUR` is €16.30.
- When `service_fee_included` is true, that is the total. When it is false, say that a service fee comes on top.
- With no results, search once more with a larger `radiusKm` and say how far away the results are. If there is still nothing, say that ParkBee has nothing free there at those times and may have no location in that area. Offer other times, or help with parking outside ParkBee.

## 3. Check that the car can use it

Before recommending a location, call `get_location` for it. A location can be cheap and near, and still be too low for the car. Check the best candidate first, and the next one only when that one does not fit or the user wants to compare. Each call can show a card in the chat.

Mention only what matters to this user:

- `max_height_m` and `max_width_m`. For a van, a camper or a roof box, ask for the height if the user did not give it. Leave out locations that are too low, and warn when only a few centimetres are left.
- `narrow_entry` and `narrow_spots`, when true.
- What the user asked for, such as `ev_charging` or `wheelchair_accessible`. `ev_charging` does not mean that a charger is free.
- `notes`: how to get in, and limits such as chargers that ParkBee users may not use.
- `opening_hours`, when they arrive or leave early or late.
- `cancellation_window_minutes`: how long before arrival they can still cancel. ParkBee then refunds the parking price, not the service fee.

A field that is missing means that ParkBee does not know it. Say that instead of assuming that it is fine. Amounts under `pricing` are in whole euros or pounds, not in cents.

## 4. Recommend

Start with one recommendation and its price, then at most two alternatives with the reason to choose them, such as cheaper or nearer. Make clear that these are ParkBee locations, not all parking in the area. Where the connector shows a card with the results, do not list everything again.

**Example** (made-up locations and amounts)

> Park at Stationsplein Noord: €14.00 for 10:00 to 16:00, service fee included. Your camper of 2.60 m fits, the limit is 3.00 m. It is about 700 m from the museum in a straight line.
> Nearer: Museumkade, €17.50, about 300 m, but the limit is 2.65 m, so only 5 cm to spare.
> Shall I get the booking link for Stationsplein Noord?

## 5. Give the booking link

Call `book_parking` only after the user agreed to the location, the times and the price. Pass that price as `expected_total`, in cents, and `language` as `nl`, `de` or `fr` when the user writes in that language. Then give them the `continue_url` from the answer.

**Do not ask for a licence plate, a name, an e-mail address or payment details.** The user fills these in on parkbee.com, and the link does not use them.

- `complete_on_website`: nothing is booked or held yet. The user books and pays on that page.
- `payment_required`: the space is held until `expires_at`, and the booking is confirmed after payment.
- Only when the answer itself asks for a licence plate or an e-mail address, ask the user for it and call again.
- When the price or the times have to change, show the new total and wait for a new yes.

## 6. After booking

Look at the `id` that `book_parking` gave.

- **It starts with `chk_`**, or there is no id, such as in a new chat: the connector cannot see a booking made on the website. Say so, and point the user to the confirmation e-mail from ParkBee. Do not ask for a booking id.
- **It is another id:** call `get_booking` with it. The booking is paid only when the status is `completed`. When it expired, give the `continue_url` from that answer.

No tool can cancel or change a booking, but the user can do it, up to one hour before the start unless the confirmation gives another deadline:

- **Cancel:** open the booking in the ParkBee app, tap "Edit", then "Cancel booking". The steps are on https://help.parkbee.com/en/articles/221714-cancelling-your-booking.
- **Change the times:** use the access page in the confirmation e-mail, or the booking in the ParkBee account or app.
- **Anything else, such as a refund question or no confirmation e-mail:** support@parkbee.com.

## When something does not work

- **The ParkBee tools are not available:** tell the user to connect ParkBee on the plugin's page or under Connectors, or with `/mcp` in Claude Code. No account is needed. Do not give locations or prices from memory.
- **A tool refuses the input:** correct the format and try once more. Do not choose another arrival or departure for the user, because the price depends on it. Ask them.
- **The connector does not answer:** say so and give the user https://parkbee.com to search there.
- **The user cannot get in or out:** give what `notes` says about the entrance, in their language, and support@parkbee.com.
