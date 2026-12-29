# ParkBee for Claude

Ask Claude for parking in your own words. It finds ParkBee locations with a space free for your whole stay, shows the total price with the service fee included, and gives you a parkbee.com link to book and pay.

## Use it

Install the plugin and connect the ParkBee connector on the plugin's page. You need no account and no sign-in. Then ask, for example:

- Find parking near Amsterdam Centraal next Tuesday from 9:00 to 17:00.
- I have tickets for Carré on Saturday at eight. Where can I park, and what does it cost?
- My van is 2.10 metres high. Does it fit at the second location?

You check the location, the times and the total on parkbee.com and pay there. Claude never sees your payment details.

## What is in the plugin

- **A connector** to ParkBee's own server at `https://parkbee.com/mcp`. It can search for parking, show the details of a location, give a link to book, and show the status of a booking.
- **A skill**, `find-parking`, that tells Claude how to use the connector: which times to ask for, how to read the prices, and to check height limits and cancellation times before you book.

The plugin runs no code on your computer.

## Your data

- When you search, Claude sends ParkBee the place and the times. ParkBee does not get your conversation.
- Your licence plate and e-mail address are sent only if you give them to make a booking. ParkBee uses them for that booking: to let you in and out, and to send the confirmation.
- The plugin stores nothing itself. ParkBee keeps booking and payment records for 7 years, as tax rules require. See the [privacy policy](https://parkbee.com/en/privacy).

## Help

- How the connector works: https://parkbee.com/mcp/docs
- Questions about a booking or this plugin: support@parkbee.com
- Security reports: security@parkbee.com

## License

The files in this repository are under the MIT license. The license does not cover the ParkBee name, the ParkBee logo or the ParkBee service.
