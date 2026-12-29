# ParkBee for Claude

Ask Claude for parking in your own words. It finds ParkBee locations with a space free for your whole stay, shows the price for your exact times, and gives you a parkbee.com link to book and pay. ParkBee has locations in the Netherlands, Belgium, Germany and the United Kingdom.

## Use it

1. Add the ParkBee plugin from Claude's directory. In Claude Code, use `/plugin directory`.
2. Connect the ParkBee connector on the plugin's page. You need no account and no sign-in. On a Team or Enterprise plan, an Owner adds the connector first.

Then ask, for example:

- Find parking near Amsterdam Centraal next Tuesday from 9:00 to 17:00.
- We have theatre tickets in Antwerp on Saturday at eight. Where can we park, and what does it cost?
- My van is 2.10 metres high. Where can I leave it near Utrecht Centraal tomorrow?

You check the location, the times and the total on parkbee.com and pay there. Claude never sees your payment details.

## What is in the plugin

- **A connector** to ParkBee's own server at `https://parkbee.com/mcp`. It searches for parking, shows the details of a location, and gives a link to book. Where ParkBee can book directly, it holds a space until you pay and shows the status of that booking.
- **A skill**, `find-parking`, that tells Claude how to use the connector: which times to ask for, how to read the prices, and to check height limits and cancellation times first.

The plugin runs no code on your computer.

## Your data

- When you search, Claude sends ParkBee the place and the times.
- You fill in your licence plate, your e-mail address and your payment details on parkbee.com, not in Claude. The booking tool also has fields for a name, an e-mail address and a licence plate. The skill tells Claude not to ask for them, unless ParkBee's answer needs them to make the booking.
- The plugin itself stores nothing. What ParkBee keeps and for how long is described in [ParkBee for AI assistants](https://parkbee.com/mcp/docs). See also the [privacy policy](https://parkbee.com/en/privacy).

## If something does not work

- **Claude does not use ParkBee:** check that the ParkBee connector is connected and switched on for the chat. In Claude Code, use `/mcp`.
- **No location found:** try a wider area or other times. ParkBee may have no location there.
- **The price changed:** ask Claude to search again.

## Help

- How the connector works: https://parkbee.com/mcp/docs
- Change or cancel a booking: https://help.parkbee.com/en/articles/221714-cancelling-your-booking
- Questions about a booking or this plugin: support@parkbee.com
- Security reports: security@parkbee.com

## License

The files in this repository, except the icon, are under the MIT license. The license does not cover the ParkBee name, the ParkBee logo or the ParkBee service.
