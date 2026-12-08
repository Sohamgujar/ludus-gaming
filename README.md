# LUDUS Gaming Lounge

Website for LUDUS Gaming Lounge: rates, a floor-plan seat picker for the 4 PCs
(PC 1–2 on bean bags along the left wall, PC 3–4 on sofas on the right), games,
snacks and visit info. It is a single static page: `index.html`.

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

Seat availability on the floor plan is sample data; the real token comes from ZeroLeak.
