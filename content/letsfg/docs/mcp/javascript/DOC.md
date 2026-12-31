---
name: mcp
description: "LetsFG MCP server: search and book flights and hotels from any AI agent. Live fares from more than 200 airlines, bookable hotel rates, reserve now and pay later, price watch."
metadata:
  languages: "javascript"
  versions: "2026.5.81"
  revision: 3
  updated-on: "2026-12-31"
  source: maintainer
  tags: "letsfg,mcp,flights,hotels,travel,airlines,booking,search"
---
# LetsFG MCP Server

LetsFG searches and books flights and hotels. The hosted server is `https://letsfg.co/mcp` (Streamable HTTP, OAuth 2.1 with PKCE and Dynamic Client Registration). Connecting is one tap on letsfg.co, with no card and no API key.

Do not register a Developer API account to use the MCP. That is a separate, paid product.

## Connect

```bash
claude mcp add --transport http letsfg https://letsfg.co/mcp
```

```json
{
  "mcpServers": {
    "letsfg": { "url": "https://letsfg.co/mcp" }
  }
}
```

ChatGPT, Claude and Perplexity list LetsFG in their own directories, so no URL is needed there.

Only for a client that cannot add a remote server, run the local package. It has fewer tools:

```bash
npx letsfg auth        # sign in once in the browser
npx -y letsfg-mcp
```

## Flights

1. `search_flights` `{origin, destination, date_from}`, plus `return_from`, `adults`, `children`, `infants`. Returns a `search_id`. `find_airports` turns a place name into codes. `search_flights_flexible_dates`, `search_multi_city_flights` and `explore_destinations` cover open dates, several cities and open destinations.
2. `get_flight_results` `{search_id}`. Call it again while the search runs. Each offer has an `offer_id` and its total price.
3. `book_flight` `{search_id, offer_id, passengers, contact_email}`. Send the whole party in one call, with real names and a real e-mail.
4. `get_flight_booking` `{booking_ref}` every 20 to 30 seconds, until `completed` (with the airline's booking reference) or `failed`.

An offer on separate tickets is marked. Tell the traveller that a missed connection is not protected.

## Hotels

1. `search_hotels` `{location, checkin, checkout}`. Returns a `search_id`.
2. `get_hotel_results` `{search_id}` until it is done. Each rate has a `booking_handle`.
3. `get_hotel_details` `{search_id, hotel_code}` for rooms, rates and cancellation terms.
4. `book_hotel` `{booking_handle, guests, email, phone}`. Send the handle back unchanged, and one name per guest.
5. `get_hotel_booking` `{booking_job_id}` until `succeeded` or `failed`. `cancel_hotel_booking` cancels a refundable stay before its free-cancellation date.

**Reserve now, pay later:** search with `reserve_now_pay_later: true`. Those rates have `pay_later_until`. No payment, no card and no deposit; a room that is not paid by that day is cancelled and nothing is owed.

## Booking and paying

`book_flight` and `book_hotel` answer `confirmation_required`. The traveller reviews the trip, approves it and pays on letsfg.co. Some bookings are approved from an e-mail LetsFG sends. The agent cannot approve a booking. If a booking fails, the traveller gets a full refund.

Never call a booking tool twice for the same trip while one is in progress. `needs_attention` or `attention` means a person at LetsFG is checking it.

## Price watch

`watch_price` follows a flight trip or a stay. LetsFG does not re-check on its own: call `check_price` once a day from a scheduled task.

## Links

- Full guide: https://letsfg.co/developers/docs/mcp/
- Source: https://github.com/LetsFG/LetsFG
