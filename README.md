# Model Context Protocol (MCP) Server Documentation: Hotel Booking App

## 1. Overview & Architecture

The **Hotel Booking MCP Server** exposes hotel discovery, real-time inventory, pricing, and reservation management capabilities to AI assistants (such as Claude, Cursor, or custom agent clients) via the **Model Context Protocol (MCP)**.

### Communication & Transport

* **Protocol:** JSON-RPC 2.0 over **Streamable HTTP** (for remote cloud servers) or **stdio** (for local CLI execution).
* **Stateless Transport:** Requests operate statelessly without requiring persistent server-side session state.
* **Dynamic Discovery:** Clients query `tools/list` on initialization to fetch the live JSON schemas for all enabled tools and parameters.

### Authentication

Every HTTP request to the MCP endpoint requires authentication headers:

* `Authorization: Bearer <API_KEY>` (or partner-specific headers such as `x-booking-authorization` and `x-booking-affiliate-id`).
* **Rate Limiting:** Standard limit of `100 requests/minute` per IP/key; returns `HTTP 429` with a `Retry-After` header when exceeded.

---

## 2. MCP Tools Specification

Tools are divided into **Read/Discovery** (safe, idempotent) and **Write/Transactional** (mutates inventory or creates financial/booking records).

### A. Search & Discovery Tools

#### 1. `search_hotels`

Searches available properties matching destination, dates, occupancy, and filters.

* **Parameters:**
* `destination` *(string, required)*: City, landmark, district, property name, or IATA code (e.g., `"Lahore"`, `"Manhattan"`, `"JFK"`).
* `check_in` *(string, required)*: ISO-8601 date (`YYYY-MM-DD`).
* `check_out` *(string, required)*: ISO-8601 date (`YYYY-MM-DD`).
* `adults` *(integer, default: `2`)*: Number of adult guests.
* `children` *(integer, default: `0`)*: Number of children.
* `rooms` *(integer, default: `1`)*: Number of rooms requested.
* `filters` *(object, optional)*:
* `max_price_per_night` *(number)*
* `min_star_rating` *(integer, 1–5)*
* `amenities` *(array of strings, e.g., `["wifi", "pool", "parking", "breakfast"]`)*
* `free_cancellation` *(boolean)*




* **Returns:** Array of matching properties containing `hotel_id`, `name`, `star_rating`, `address`, `coordinates`, `lowest_nightly_rate`, `currency`, `thumbnail_url`, and `cancellation_summary`.

#### 2. `get_hotel_details`

Retrieves comprehensive metadata, policies, and room categories for a specific property.

* **Parameters:**
* `hotel_id` *(string, required)*: Unique property identifier.


* **Returns:** Full description, check-in/check-out times, house rules, full facility list, photo gallery URLs, and guest review score breakdown.

#### 3. `check_room_availability`

Queries real-time room allotment, rate plans, and total pricing for specific dates.

* **Parameters:**
* `hotel_id` *(string, required)*
* `check_in` *(string, required)*: `YYYY-MM-DD`
* `check_out` *(string, required)*: `YYYY-MM-DD`
* `guests` *(integer, required)*


* **Returns:** List of available `room_type_id` entries, remaining inventory count, bed configuration, meal plan (`RO`, `BB`, `HB`), taxes/fees breakdown, and `rate_token` (required for booking).

---

### B. Reservation & Booking Tools

#### 4. `create_booking`

Locks inventory and confirms a reservation using a valid `rate_token`.

> **Client Implementation Note:** Because this tool commits a reservation and triggers payment/billing, clients should require explicit human-in-the-loop confirmation before execution.

* **Parameters:**
* `hotel_id` *(string, required)*
* `room_type_id` *(string, required)*
* `rate_token` *(string, required)*: Short-lived token returned by `check_room_availability` guaranteeing quoted price.
* `check_in` *(string, required)*: `YYYY-MM-DD`
* `check_out` *(string, required)*: `YYYY-MM-DD`
* `primary_guest` *(object, required)*:
* `first_name` *(string)*
* `last_name` *(string)*
* `email` *(string)*
* `phone` *(string)*


* `special_requests` *(string, optional)*
* `idempotency_key` *(string, required)*: UUID v4 to prevent duplicate bookings on network retries.


* **Returns:** `booking_id`, `confirmation_code`, `status` (`CONFIRMED` | `PENDING`), `total_charged`, and `cancellation_deadline`.

#### 5. `get_booking`

Fetches full reservation status, itinerary details, and invoice data.

* **Parameters:**
* `booking_id` *(string, optional)*
* `confirmation_code` *(string, optional)* *(Requires either `booking_id` or `confirmation_code`)*


* **Returns:** Normalized reservation record including guest info, room details, payment status, fare/cancellation rules, and property contact details.

#### 6. `list_bookings`

Searches or lists reservations for a guest account or property.

* **Parameters:**
* `guest_email` *(string, optional)*
* `status` *(string, optional)*: `"UPCOMING"` | `"COMPLETED"` | `"CANCELLED"`
* `limit` *(integer, default: `10`, max: `100`)*


* **Returns:** Paginated list of booking summaries.

#### 7. `modify_booking`

Updates dates, guest counts, or room upgrades on an existing reservation.

* **Parameters:**
* `booking_id` *(string, required)*
* `new_check_in` *(string, optional)*: `YYYY-MM-DD`
* `new_check_out` *(string, optional)*: `YYYY-MM-DD`
* `new_room_type_id` *(string, optional)*
* `special_requests` *(string, optional)*


* **Returns:** Updated reservation object and any price differential (`refund_amount` or `additional_charge`).

#### 8. `cancel_booking`

Cancels an active reservation and processes applicable refunds according to rate rules.

* **Parameters:**
* `booking_id` *(string, required)*
* `reason` *(string, optional)*


* **Returns:** `booking_id`, `status: "CANCELLED"`, `penalty_fee`, and `refund_amount`.

---

## 3. MCP Resources & Prompts

In addition to executable tools, the server exposes read-only **Resources** and reusable **Prompt Templates** via standard MCP primitives:

| Primitive Type | URI / Name | Description |
| --- | --- | --- |
| **Resource** | `hotel://policies/cancellation` | Standard cancellation tier definitions and refund windows. |
| **Resource** | `hotel://catalog/amenities` | Canonical list of filterable facility codes (`wifi`, `spa`, `airport_shuttle`). |
| **Resource** | `hotel://bookings/{booking_id}/invoice` | Formatted PDF/JSON receipt for a completed reservation. |
| **Prompt** | `plan_business_stay` | Guides the model to filter for high-speed Wi-Fi, flexible cancellation, and proximity to transit/business districts. |
| **Prompt** | `compare_options` | Generates a side-by-side matrix of top 3 properties comparing total price (with taxes), location, and cancellation terms. |

---

## 4. Client Configuration & Integration

### Claude Desktop / Cursor (`mcp.json`)

Add the server block to your MCP client configuration file:

```json
{
  "mcpServers": {
    "hotel-booking": {
      "url": "https://api.yourdomain.com/mcp/v1",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY",
        "X-Partner-ID": "YOUR_PARTNER_ID"
      }
    }
  }
}

```

### Example JSON-RPC Tool Call (`tools/call`)

**Request:**

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "search_hotels",
    "arguments": {
      "destination": "Lahore",
      "check_in": "2026-12-15",
      "check_out": "2026-12-18",
      "adults": 2,
      "rooms": 1,
      "filters": {
        "min_star_rating": 4,
        "free_cancellation": true
      }
    }
  }
}

```

**Response:**

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "Found 12 four- and five-star properties in Lahore with free cancellation."
      }
    ],
    "structuredContent": {
      "currency": "USD",
      "results": [
        {
          "hotel_id": "htl_99281",
          "name": "Pearl Continental Hotel Lahore",
          "star_rating": 5,
          "lowest_nightly_rate": 145.00,
          "free_cancellation_until": "2026-12-13T18:00:00Z"
        }
      ]
    },
    "isError": false
  }
}

```

---

## 5. Error Handling & Edge Cases

When a tool encounters an operational failure (such as sold-out inventory or expired rate quotes), it returns a standard MCP tool result with `"isError": true` and a machine-readable error code so the LLM can self-correct:

| Error Code | Cause | Recommended Agent Recovery |
| --- | --- | --- |
| `RATE_TOKEN_EXPIRED` | Price/availability lock timed out (typically after 15 mins). | Re-run `check_room_availability` to fetch a fresh `rate_token` and confirm any price change with the user. |
| `INVENTORY_UNAVAILABLE` | Last room sold prior to `create_booking`. | Call `check_room_availability` for alternative room types or nearby properties. |
| `INVALID_DATE_RANGE` | `check_out` is earlier than or equal to `check_in`, or in the past. | Prompt user for valid future dates. |
| `NON_REFUNDABLE_RATE` | `cancel_booking` called on a non-refundable reservation. | Warn user that a 100% penalty applies and request explicit confirmation before retrying with `force: true`. |

