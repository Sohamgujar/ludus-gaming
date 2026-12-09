# LUDUS Gaming Lounge

Website for LUDUS Gaming Lounge, a room with 4 PS5 stations: PS 1–2 on bean bags along
the left wall, PS 3–4 on leather sofas on the right, each with a big wall screen and a low
table for the PS5 and snacks.

It is a single static page, `index.html`, with its photos in `assets/`:

- **Walk in:** the door opens, you scroll to walk into the room, look around and pick a screen.
  The camera moves up to it and shows the view from that seat.
- **Pick your seat:** the real room from three cameras (door, top, corner). Tap a seat to
  zoom in and claim it; the top camera lights your screen and draws the path from the door.
- Rates with live happy hours, an hour-by-hour timeline, games on the PS5s with their covers, FAQ and visit info.

## Bookings go through ZeroLeak

Tokens are issued by [ZeroLeak](https://zeroleak-nu.vercel.app). The page looks itself
up on ZeroLeak by its own web address, so it must be **connected** to the LUDUS business:

1. Host this page on its real domain (https).
2. Open it with `?zeroleak=connect`, click **Connect with ZeroLeak**, log in to the LUDUS
   business on ZeroLeak and click Allow.

What customers see then:

| ZeroLeak status | On this page |
| --- | --- |
| Not connected / booking off | "Online booking isn't live yet" |
| Connected | "Get your token on ZeroLeak" (seats and time go along with the request) |
| Integrated (switched on by the ZeroLeak team) | Log in here, request a token here, and the token number appears here live once reception accepts it |

The ZeroLeak backend address is set at the top of the ZeroLeak section of the script
(`ZL.api`).

Seat availability shown on the page is sample data; the real token comes from ZeroLeak.
