# Roam API Integration Guide

> **Purpose of this document:** This is a complete, self-contained reference for integrating with the Roam Booking, Charge, and Webhook Events APIs. It is written to be handed directly to an AI coding assistant (e.g. Claude Code) so it can implement a full integration without needing to consult external pages. All endpoints, parameters, statuses, error codes, and event payloads below are drawn directly from Roam's official developer documentation.

---

## 1. Overview

Roam provides a REST-based API suite for embedding travel booking and payment workflows into third-party applications. The suite consists of two cooperating APIs plus a webhook events system:

| Component | Purpose |
|---|---|
| **Booking API** | Create/manage bookings and their operational metadata (traveller info, dates, status, itinerary) |
| **Charge API** | Create/manage the financial structure of a booking (deposits, balances, refunds, FX, payouts) |
| **Webhook Events** | Real-time push notifications when bookings, charges, or payments change state |

A booking is always created first via the Booking API. One or more charges are then created against that booking via the Charge API. A single `Booking_Summary_Link` is generated per booking, which travellers use to view and pay their balance.

A sandbox environment is available for testing with dummy data before going live.

---

## 2. Environments & Base URLs

| API | Environment | Base URL |
|---|---|---|
| Booking API | Sandbox | `https://rest.synatic.com/roamdev/booking` |
| Booking API | Production | `https://rest.synatic.com/roamprod/booking` |
| Charge API | Sandbox | `https://rest.synatic.com/roamdev/charge` |
| Charge API | Production | `https://rest.synatic.com/roamprod/charge` |

All endpoint paths below (e.g. `/create`) are relative to the appropriate base URL for the API and environment in use.

---

## 3. Authentication

All requests are authenticated using an API key. **Each API (Booking, Charge) uses its own independently issued key.** Keys are per-environment and are issued/managed by Roam technical support — they are not self-service.

Include the key on every request as a header:

```
X-API-KEY: <your-key>
```

There is no OAuth flow for these two APIs; authentication is API-key only.

---

## 4. Booking API

Base path: see [Environments](#2-environments--base-urls). All operations are `POST` requests with a JSON body.

### 4.1 `POST /create` — CreateBooking

Creates a new booking. This is the parent record that all subsequent charges and payments relate to.

**Request body**

| Field | Type | Required | Description |
|---|---|---|---|
| `Account_Id` | string | ✅ | Unique ID of the account |
| `Consultant_Email` | string | ✅ | Email of the consultant managing the booking; must match a consultant on the Roam platform |
| `Quote_Reference` | string | ✅ | Your internal CRM reference. Must be unique across the whole Roam platform |
| `Passengers` | integer | ✅ | Number of passengers |
| `TXN_Currency` | string | ✅ | Transaction currency the traveller will pay in. Allowed: `USD`, `AUD`, `GBP`, `EUR`, `CAD`, `SGD`, `AED` |
| `Travel_Start_Date` | string (`YYYY-MM-DD`) | ✅ | Start date of travel |
| `Travel_End_Date` | string (`YYYY-MM-DD`) | ✅ | End date of travel |
| `Client_First_Name` | string | ✅ | Client's first name |
| `Client_Last_Name` | string | — | Client's last name |
| `Client_Email` | string | — | Client's email (used as the checkout email; populate to control the test/live recipient) |
| `Itinerary_Link` | string (URL) | — | Link to a digital itinerary; rendered as a clickable button to travellers |

```json
{
  "Account_Id": "9a1XXXXXXXXX",
  "Consultant_Email": "consultant@company.com",
  "Quote_Reference": "REF-12345",
  "Passengers": 3,
  "TXN_Currency": "USD",
  "Travel_Start_Date": "2024-12-01",
  "Travel_End_Date": "2024-12-10",
  "Client_First_Name": "Jane",
  "Client_Last_Name": "Bloggs",
  "Client_Email": "jane.bloggs@example.com",
  "Itinerary_Link": "https://itinerarylink.com"
}
```

**Success response (200)**

```json
{
  "success": true,
  "message": "Booking has successfully been created.",
  "Booking_Id": "BKG-00101",
  "Validity_Date": "2024-10-29",
  "TXN_Currency": "USD",
  "Proceeding": true,
  "Confirmed": false,
  "Booking_Total": 0,
  "Deposit_Total": 0,
  "Balance_Total": 0,
  "Deposit_Due_Date": "2024-10-24",
  "Balance_Due_Date": "2026-07-29",
  "Funds_Received": 0,
  "Funds_Outstanding": 0,
  "Booking_Summary_Link": "https://go.roam.global/s/booking?id=ABC123XYZ789",
  "Quote_Reference": "REF-12345",
  "Client_Email": "jane.bloggs@example.com",
  "Client_First_Name": "Jane",
  "Client_Last_Name": "Bloggs",
  "Passengers": 3,
  "Travel_Start_Date": "2024-12-01",
  "Travel_End_Date": "2024-12-10",
  "Itinerary_Link": "https://itinerarylink.com",
  "Record_Link": "https://partner.roam.global/s/booking/a00Pv00000FvPdo"
}
```

**Possible errors:** `ERR001`, `ERR005`, `ERR012` (see [Error Codes](#7-error-codes)).

---

### 4.2 `POST /update` — UpdateBooking

Updates an existing booking. Used to change traveller/trip details, refresh FX rates, and to move the booking through its lifecycle via `Proceeding`.

**Request body**

| Field | Type | Required | Description |
|---|---|---|---|
| `Account_Id` | string | ✅ | Unique ID of the account |
| `Consultant_Email` | string | ✅ | Consultant email |
| `Booking_Id` | string | ✅ | ID of the booking to update |
| `Quote_Reference` | string | — | CRM reference |
| `Passengers` | integer | — | Number of passengers |
| `TXN_Currency` | string | — | Transaction currency (cannot be changed once booking is `Confirmed` — see `ERR006`) |
| `Travel_Start_Date` | string (`YYYY-MM-DD`) | — | Start date of travel |
| `Travel_End_Date` | string (`YYYY-MM-DD`) | — | End date of travel |
| `Client_First_Name` | string | — | Client first name |
| `Client_Last_Name` | string | — | Client last name |
| `Client_Email` | string | — | Client email |
| `Itinerary_Link` | string (URL) | — | Itinerary link |
| `Proceeding` | boolean | — | See [Booking Statuses](#51-booking-statuses) and [Validity Dates](#53-validity-dates--rate-refresh-logic) |
| `Refresh_Rates` | boolean | — | Refresh FX rates on all unbooked charges |
| `Force_Rate_Refresh` | boolean | — | Force a rate refresh even if the booking is still within its validity window |

```json
{
  "Booking_Id": "BKG-00101",
  "Account_Id": "9a1XXXXXXXXX",
  "Consultant_Email": "consultant@company.com",
  "Quote_Reference": "REF-12345",
  "Passengers": 5,
  "TXN_Currency": "EUR",
  "Travel_Start_Date": "2024-11-15",
  "Travel_End_Date": "2024-11-30",
  "Client_First_Name": "Jane",
  "Client_Last_Name": "Bloggs",
  "Client_Email": "jane.bloggs@example.com",
  "Itinerary_Link": "https://itinerarylink.com",
  "Proceeding": true,
  "Refresh_Rates": true,
  "Force_Rate_Refresh": true
}
```

**Success response (200):** same shape as `CreateBooking`'s response, reflecting updated values.

**Possible errors:** `ERR003`, `ERR006`, `ERR007`, `ERR008`, `ERR009`, `ERR010`, `ERR011`, `ERR012`, `ERR013`, `ERR014`.

---

### 4.3 `POST /getdetails` — GetBookingDetails

Retrieves full details for a booking, including its nested charges and payments.

**Request body**

| Field | Type | Required |
|---|---|---|
| `Account_Id` | string | ✅ |
| `Consultant_Email` | string | ✅ |
| `Booking_Id` | string | ✅ |

```json
{
  "Account_Id": "9a1XXXXXXXXX",
  "Consultant_Email": "consultant@example.com",
  "Booking_Id": "BKG-00101"
}
```

**Success response (200)**

```json
{
  "success": true,
  "message": "Booking details have successfully been returned.",
  "Booking_Id": "BKG-00101",
  "Validity_Date": "2024-10-29",
  "TXN_Currency": "USD",
  "Proceeding": true,
  "Confirmed": false,
  "Booking_Total": 0,
  "Deposit_Total": 0,
  "Balance_Total": 0,
  "Deposit_Due_Date": "2024-10-24",
  "Balance_Due_Date": "2026-07-29",
  "Funds_Received": 0,
  "Funds_Outstanding": 0,
  "Booking_Summary_Link": "https://go.roam.global/s/booking?id=ABC123XYZ789",
  "Quote_Reference": "REF-12345",
  "Client_Email": "jane.bloggs@example.com",
  "Client_First_Name": "Jane",
  "Client_Last_Name": "Bloggs",
  "Passengers": 3,
  "Travel_Start_Date": "2024-12-01",
  "Travel_End_Date": "2024-12-10",
  "Itinerary_Link": "https://itinerarylink.com",
  "Record_Link": "https://partner.roam.global/s/booking/a00Pv00000FvPdo",
  "Charges": [
    {
      "Charge_Id": "CHG-00101",
      "TXN_Total": 1295,
      "BSE_Total": 30000,
      "BSE_Currency": "ZAR",
      "Type": "Deposit",
      "Due_Date": "2024-11-14",
      "Beneficiary_1_Id": "BENF101",
      "Beneficiary_2_Id": "BENF102",
      "Beneficiary_3_Id": "BENF103",
      "Supplier_1_Amount": 30000,
      "Supplier_2_Amount": 2000,
      "Supplier_3_Amount": 1000,
      "Paid": false,
      "Booked": false,
      "Completed": false,
      "Paid_Out": false
    }
  ],
  "Payments": [
    {
      "Payment_Id": "PAY-00101",
      "Received_Date": "2024-10-17",
      "Method": "Credit Card",
      "Type": "Deposit",
      "Currency": "USD",
      "Amount": 30000
    }
  ]
}
```

**Possible errors:** `ERR003`.

---

### 4.4 `POST /getcharges` — GetCharges

Retrieves all charges related to a specific booking (same `Charges` array shape as in `GetBookingDetails`, returned standalone).

**Request body:** identical to `GetBookingDetails` (`Account_Id`, `Consultant_Email`, `Booking_Id`, all required).

**Success response (200)**

```json
{
  "success": true,
  "message": "Charge details have successfully been returned.",
  "Charges": [
    {
      "Charge_Id": "CHG-00101",
      "TXN_Total": 1295,
      "BSE_Total": 30000,
      "BSE_Currency": "ZAR",
      "Type": "Deposit",
      "Due_Date": "2024-11-14",
      "Beneficiary_1_Id": "BENF101",
      "Beneficiary_2_Id": "BENF102",
      "Beneficiary_3_Id": "BENF103",
      "Supplier_1_Amount": 30000,
      "Supplier_2_Amount": 2000,
      "Supplier_3_Amount": 1000,
      "Paid": false,
      "Booked": false,
      "Completed": false,
      "Paid_Out": false
    }
  ]
}
```

**Possible errors:** `ERR003`.

---

### 4.5 `POST /getpayments` — GetPayments

Retrieves all payments related to a specific booking.

**Request body:** identical to `GetBookingDetails` (`Account_Id`, `Consultant_Email`, `Booking_Id`, all required).

**Success response (200)**

```json
{
  "success": true,
  "message": "Payment details have successfully been returned.",
  "Payments": [
    {
      "Payment_Id": "PAY-00101",
      "Received_Date": "2024-10-17",
      "Method": "Credit Card",
      "Type": "Deposit",
      "Currency": "USD",
      "Amount": 30000
    }
  ]
}
```

**Possible errors:** `ERR003`.

---

## 5. Charge API

Base path: see [Environments](#2-environments--base-urls). All operations are `POST` requests with a JSON body. Charges represent the payment schedule (deposits/balances/etc.) within a booking, similar to invoices raised from an accounting system.

### 5.1 `POST /create` — CreateCharge

Creates a new charge against a booking.

**Request body**

| Field | Type | Required | Description |
|---|---|---|---|
| `Account_Id` | string | ✅ | Unique ID of the account |
| `Consultant_Email` | string | ✅ | Consultant email |
| `Booking_Id` | string | ✅ | ID of the booking this charge belongs to |
| `BSE_Amount` | number | ✅ | Amount in base currency, 2 decimal places |
| `BSE_Currency` | string | ✅ | 3-character base currency code. Allowed: `ZAR`, `USD`, `EUR`, `GBP` |
| `Due_Date` | string (`YYYY-MM-DD`) | ✅ | Date the charge is due |
| `Type` | string (enum) | ✅ | One of `Deposit`, `Balance`, `Credit`, `Refund` |
| `Beneficiary_1_Id` | string | ✅ | ID of the first (primary) beneficiary/supplier |
| `Beneficiary_2_Id` | string | — | ID of a second beneficiary |
| `Beneficiary_3_Id` | string | — | ID of a third beneficiary |
| `Supplier_2_Amount` | number | — | Payout amount to beneficiary 2 |
| `Supplier_3_Amount` | number | — | Payout amount to beneficiary 3 |
| `API_Transaction_Id` | string | — | Caller-supplied ID for API-side tracking/idempotency |

> Note: `BSE_Amount` is the amount you send; once created, it is converted at a locked exchange rate into `TXN_Total`, which rolls up into the parent booking's totals.

```json
{
  "Account_Id": "9a1XXXXXXXXX",
  "Consultant_Email": "consultant@company.com",
  "Booking_Id": "BKG-00101",
  "BSE_Amount": 1500,
  "BSE_Currency": "ZAR",
  "Due_Date": "2024-02-09",
  "Type": "Balance",
  "Beneficiary_1_Id": "BENIF001",
  "Beneficiary_2_Id": "BENIF002",
  "Beneficiary_3_Id": "BENIF003",
  "Supplier_2_Amount": 150,
  "Supplier_3_Amount": 50,
  "API_Transaction_Id": "API-12345-TRANS"
}
```

**Success response (200)**

```json
{
  "success": true,
  "message": "Charge has successfully been created.",
  "Charge_Id": "CHG-00101",
  "TXN_Total": 1500,
  "BSE_Total": 150,
  "BSE_Currency": "ZAR",
  "Type": "Balance",
  "Due_Date": "2024-02-09",
  "Beneficiary_1_Id": "BENIF001",
  "Beneficiary_2_Id": "BENIF002",
  "Beneficiary_3_Id": "BENIF003",
  "Supplier_1_Amount": 1300,
  "Supplier_2_Amount": 150,
  "Supplier_3_Amount": 50,
  "Paid": false,
  "Booked": true,
  "Completed": false,
  "Paid_Out": false
}
```

**Possible errors:** `ERR003`, `ERR015`, `ERR016`, `ERR017`, `ERR018`, `ERR019`, `ERR020`, `ERR021`, `ERR027`.

---

### 5.2 `POST /update` — UpdateCharge

Updates an existing charge. **The parent booking's `Proceeding` must be `false`** to edit a charge (see `ERR022`).

**Request body**

| Field | Type | Required | Description |
|---|---|---|---|
| `Account_Id` | string | ✅ | Unique ID of the account |
| `Consultant_Email` | string | ✅ | Consultant email |
| `Booking_Id` | string | ✅ | Parent booking ID |
| `Charge_Id` | string | ✅ | ID of the charge to update |
| `BSE_Amount` | number | — | Updated base-currency amount |
| `Type` | string (enum) | — | One of `Deposit`, `Balance`, `Credit`, `Refund` |
| `Due_Date` | string (`YYYY-MM-DD`) | — | New due date (cannot be changed once `Booked` — see `ERR024`) |
| `Beneficiary_1_Id` | string | — | First beneficiary ID |
| `Beneficiary_2_Id` | string | — | Second beneficiary ID |
| `Beneficiary_3_Id` | string | — | Third beneficiary ID |
| `Supplier_2_Amount` | number | — | Payout amount to beneficiary 2 |
| `Supplier_3_Amount` | number | — | Payout amount to beneficiary 3 |

```json
{
  "Account_Id": "9a1XXXXXXXXX",
  "Consultant_Email": "consultant@company.com",
  "Booking_Id": "BKG-00101",
  "Charge_Id": "CHG-00101",
  "BSE_Amount": 1600,
  "Type": "Balance"
}
```

**Success response (200):** same shape as `CreateCharge`'s response, reflecting updated values.

**Possible errors:** `ERR022`, `ERR023`, `ERR024`, `ERR025`, `ERR026`.

---

### 5.3 `POST /getdetails` — GetChargeDetails

Retrieves details for a single charge.

**Request body**

| Field | Type | Required |
|---|---|---|
| `Account_Id` | string | ✅ |
| `Consultant_Email` | string | ✅ |
| `Booking_Id` | string | ✅ |
| `Charge_Id` | string | ✅ |

```json
{
  "Account_Id": "9a1XXXXXXXXX",
  "Consultant_Email": "consultant@company.com",
  "Booking_Id": "BKG-00101",
  "Charge_Id": "CHG-00101"
}
```

**Success response (200):** same shape as `CreateCharge`'s response.

**Possible errors:** `ERR004`.

---

## 6. Data Model & Lifecycle

### 6.1 Booking Statuses

Derived from the combination of `Proceeding` and `Confirmed`:

| Status | Proceeding | Confirmed | Description |
|---|---|---|---|
| Quote | `false` | `false` | Charges can be added/updated. Payment gateway closed. |
| Proceeding | `true` | `false` | No charges can be added/updated. Payment gateway open. |
| Confirmed | `true` | `true` | Payment received. `TXN_Currency` locked. Charge exchange rates guaranteed. Gateway open. |
| Amending | `false` | `true` | A confirmed booking reopened for amendments. Gateway closed. |

### 6.2 Charge Statuses

Derived from `Booked`, `Completed`, `Paid_Out`, and `Paid`. **The parent booking's `Proceeding` must be `false` to edit any charge field.**

| Status | Booked | Completed | Paid_Out | Description |
|---|---|---|---|---|
| Open | `false` | `false` | `false` | Any field can be updated |
| Booked | `true` | `false` | — | FX rate booked in. Due date locked; other fields editable |
| Completed | `true` | `true` | `false` | FX conversion done. Only supplier payment details editable |

`Paid` is a separate boolean returned alongside these three flags on every charge object (`CreateCharge`, `UpdateCharge`, `GetChargeDetails`, and the nested `Charges` arrays in `GetBookingDetails`/`GetCharges`). Per Roam's documentation: **it indicates whether sufficient payments have been received against the booking to fund that specific charge.** Payments are applied to charges in order of `Due_Date`, oldest first — so a later charge cannot show `Paid: true` until all earlier-due charges on the same booking are funded. `Paid` is distinct from `Paid_Out` (which reflects supplier payout status, not traveller funding): a charge can be `Paid: true` while `Paid_Out: false` (funds received from the traveller but not yet paid out to the supplier).

### 6.3 Validity Dates & Rate Refresh Logic

`Validity_Date` is set on booking creation (default ~7 days out, account-dependent) and defines how long quoted FX rates remain valid. A booking can only become `Confirmed` if payment is received while rates are valid.

`Proceeding` can only be set to `true` if `Validity_Date >= today`. If the booking has expired, use `UpdateBooking` with `Refresh_Rates` / `Force_Rate_Refresh`:

| Validity Date | Refresh_Rates | Force_Rate_Refresh | Result |
|---|---|---|---|
| In past | `true` | `false` | Rates refreshed; validity date moved to the future |
| In future | `true` | `false` | No-op — booking already valid |
| In future | `true` | `true` | Rates force-refreshed and validity date extended, even though still valid (use to give traveller more time) |
| Either | `false` | `true` | No-op — refresh trigger (`Refresh_Rates`) not set |

`Proceeding` and these refresh flags can be set in the same `UpdateBooking` call.

To add an **amendment charge** to a confirmed booking: set `Proceeding = false` (auto-refreshes rates if invalid, but does not affect already-`Booked` charges), make your changes via the Charge API, then set `Proceeding = true` again to reopen the gateway.

### 6.4 Key Parameters Reference

**Account-level**

| Parameter | Description |
|---|---|
| `Account_Id` | The ID of your Roam account, used in authentication flows. Not something you generate — the Roam technical team shares this with you once your account has been set up. |

**Booking-level**

| Parameter | Description |
|---|---|
| `TXN_Currency` | Currency the traveller pays in. Set to traveller's regional preference where possible. Allowed: `USD`, `AUD`, `GBP`, `EUR`, `CAD`, `SGD`, `AED` |
| `Quote_Reference` | Your CRM's internal reference. Must be globally unique in Roam; used in payout reports |
| `Consultant_Email` | Must match a consultant record already on the Roam platform; used in auth flows |

**Charge-level**

| Parameter | Description |
|---|---|
| `BSE_Currency` | Currency your business invoices in / is paid out in. Typically matches the underlying service currency. Allowed: `ZAR`, `USD`, `EUR`, `GBP` |
| `Due_Date` | Date shown to travellers as payment due date. Early payment is held until this date before the charge completes |
| `Beneficiary_N_Id` | The ID of a bank account beneficiary as stored on the Roam platform (`N` = 1, 2, or 3 — up to three beneficiaries per charge, one per `Beneficiary_1_Id`/`_2_Id`/`_3_Id`). **This is not something your application generates or looks up on its own** — it must be requested from the Roam technical team, who provision the beneficiary record and share the ID back with you before you can reference it in a `CreateCharge`/`UpdateCharge` call. |

### 6.4.1 Before You Make a Call — Required Setup Values

Every request to either API — Booking or Charge — depends on identifiers that Roam and your system exchange out of band, during onboarding, before any code runs. None of these can be discovered, generated, or validated at runtime; if any is missing, calls will fail regardless of how correctly everything else is implemented.

| Value | Direction | Where it's used | How it's obtained |
|---|---|---|---|
| `Account_Id` | Roam → you | Every Booking API and Charge API call | Shared by the Roam technical team once your account is set up |
| `Consultant_Email` | You → Roam | Every Booking API and Charge API call | You supply this to Roam so it's registered against a consultant record; the call fails with `ERR002` if it doesn't match what Roam has on file |
| `Beneficiary_N_Id` | Roam → you | `CreateCharge` / `UpdateCharge` only (`Beneficiary_1_Id` required, `_2_Id`/`_3_Id` optional for split payouts) | Shared by the Roam technical team once your beneficiary bank account details are set up on their platform |

Treat these three as onboarding prerequisites rather than integration logic: resolve and store them (in config or a secrets manager, alongside your API keys) before writing or testing any call, and don't build any lookup/fallback logic that assumes your application can derive or verify them on its own.

### 6.5 Typical End-to-End Integration Flow

1. **Create the booking** — `CreateBooking` with traveller info, dates, consultant, `TXN_Currency`, and optional `Itinerary_Link`.
2. **Create charges** — one or more `CreateCharge` calls define the payment schedule (deposit/balance) in `BSE_Currency`. Each charge's `BSE_Amount` converts to `TXN_Total` and rolls up into the booking totals.
3. **Present for payment** — share `Booking_Summary_Link` with the traveller (stable for the booking's lifetime). Call `UpdateBooking` with `Proceeding: true` to open the payment gateway (status moves Quote → Proceeding).
4. **First payment received** — booking becomes `Confirmed`; FX rates on all charges are locked regardless of later market movement.
5. **Monitor ongoing state** — subscribe to webhooks (see [§7](#7-webhooks--event-notifications)) instead of polling, for booking/charge/payment updates.
6. **Amendments** — set `Proceeding: false`, edit via Booking/Charge APIs, then set `Proceeding: true` again.

**Payment reconciliation:** payments are always denominated in the booking's `TXN_Currency` and are allocated automatically to charges in order of `Due_Date`, oldest first. A given charge's `Paid` flag only flips to `true` once enough funds have arrived to cover it and all earlier-due charges on the same booking.

### 6.6 Sandbox Test Payment Flow

1. `CreateBooking` with dummy traveller details (set `Client_Email` to an internal test address).
2. `CreateCharge` with a near-term `Due_Date`.
3. `UpdateBooking` with `Proceeding: true` to open the gateway.
4. Open the returned `Booking_Summary_Link` and click **Pay Now**.
5. Complete checkout using the test card:

   | Field | Value |
   |---|---|
   | Card Number | `4242 4242 4242 4242` |
   | Expiry Date | Any future date |
   | CVC | Any 3 digits |

   > Only **card** payments are reconciled to a booking in the sandbox.
6. On success: a confirmation screen displays, a confirmation email is sent to `Client_Email`, a `payment.created`/`payment.updated` webhook fires, the booking is confirmed, and `Booking_Summary_Link` reflects the reconciled payment after refresh.

---

## 7. Webhooks / Event Notifications

### 7.1 Overview

Roam pushes real-time HTTP POST notifications as bookings, charges, and payments change state, removing the need for polling. Each payload is a JSON representation of the **current state** of the affected record at the time the event fired. All event types are delivered to a **single configured endpoint**.

### 7.2 Configuration

Provide the following to Roam to enable webhooks:

| Parameter | Description |
|---|---|
| Webhook Endpoint URL | Your HTTPS endpoint to receive events |
| Webhook Secret Key | Secret your system generates; stored by Roam and used to sign requests |

### 7.3 Delivery Contract

Your endpoint must:
- Accept inbound HTTPS POST requests
- Return `HTTP 200 OK` immediately to acknowledge receipt — do longer-running processing asynchronously, after acknowledging, to avoid delivery delays/retries

**Request headers:**

| Header | Description |
|---|---|
| `Content-Type` | Always `application/json` |
| `x-timestamp` | Unix timestamp in milliseconds |
| `x-signature` | Shared-secret signature to verify the request originated from Roam |

Deliveries are asynchronous and can be delayed by several minutes while related processing completes. Each event includes a unique event identifier — use it for idempotent processing / duplicate detection on your side.

**Security:** Always verify `x-signature` before parsing/processing the JSON body. All deliveries are over HTTPS.

### 7.4 Event Types

| Event Type | Description |
|---|---|
| `booking.updated` | A booking record was updated |
| `charge.updated` | A charge record was updated |
| `payment.created` | A payment record was created |
| `payment.updated` | A payment record was updated |

> Note: there is no distinct `booking.created` event in this list — booking creation is initiated synchronously by your own `CreateBooking` call, and subsequent state changes arrive as `booking.updated`.

### 7.5 Event Payload Examples

Treat each payload as the source of truth for that record at the time of the event — do not assume fields not present in the payload.

**`booking.updated`**

```json
{
  "Record_Link": "https://partner.roam.global/booking/BKG-10248",
  "Itinerary_Link": null,
  "Travel_End_Date": "2026-09-18",
  "Travel_Start_Date": "2026-09-05",
  "Passengers": 2,
  "Client_Last_Name": "Walker",
  "Client_First_Name": "Emma",
  "Client_Email": "emma.walker@example.com",
  "Quote_Reference": "Q-20260905",
  "Booking_Summary_Link": "https://partner.roam.global/summary/SMRY-10248",
  "Funds_Outstanding": 1850.50,
  "Funds_Received": 549.50,
  "Balance_Due_Date": "2026-08-15",
  "Deposit_Due_Date": "2026-06-01",
  "Balance_Total": 1850,
  "Deposit_Total": 550,
  "Booking_Total": 2400,
  "Confirmed": true,
  "Proceeding": true,
  "TXN_Currency": "USD",
  "Validity_Date": "2026-06-01",
  "Booking_Id": "BKG-10248",
  "message": "Booking has successfully been updated.",
  "success": true
}
```

**`charge.updated`**

```json
{
  "Paid_Out": false,
  "Completed": false,
  "Booked": true,
  "Paid": true,
  "Supplier_3_Amount": 0,
  "Supplier_2_Amount": 0,
  "Supplier_1_Amount": 8200,
  "Beneficiary_3_Id": null,
  "Beneficiary_2_Id": null,
  "Beneficiary_1_Id": "SUPPLIER-ZAR-001",
  "Due_Date": "2026-06-01",
  "Type": "Deposit",
  "BSE_Currency": "ZAR",
  "BSE_Total": 8200,
  "TXN_Total": 550,
  "Charge_Id": "CHG-20814",
  "message": "Charge has successfully been updated.",
  "success": true
}
```

**`payment.created` / `payment.updated`**

```json
{
  "Amount": 550,
  "Currency": "USD",
  "Type": "Deposit",
  "Method": "Bank Transfer",
  "Received_Date": "2026-06-02",
  "Payment_Id": "PMT-48372",
  "message": "Payment has successfully been created.",
  "success": true
}
```

---

## 8. Error Codes

All API errors return a standardized `code`, `message`, and `description`, e.g.:

```json
{
  "success": false,
  "code": "ERR003",
  "message": "Booking not found",
  "description": "The booking id listed as a parameter in the request is not related to this account in Roam."
}
```

| Code | Message | Description |
|---|---|---|
| ERR001 | Account not found | The account id listed as a parameter in the request is not related to an account in Roam. |
| ERR002 | Consultant not found | The consultant email address listed as a parameter in the request is not related to this account in Roam. |
| ERR003 | Booking not found | The booking id listed as a parameter in the request is not related to this account in Roam. |
| ERR004 | Charge not found | The charge id listed as a parameter in the request is not related to this account in Roam. |
| ERR005 | Booking already exists | The booking Quote Reference listed as a parameter in the request needs to be unique and is already related to another booking in Roam. |
| ERR006 | TXN currency update with confirmed booking | The TXN currency cannot be changed as booking has been confirmed. |
| ERR007 | Travel start date in the past | The travel start date cannot be in the past when ticking proceeding. |
| ERR008 | Travel end date before travel start date | The travel end date cannot be before the travel start date when ticking proceeding. |
| ERR009 | Client name incomplete | At least client first or last name must be completed when ticking proceeding. |
| ERR010 | Passengers incomplete | At least one passenger must be added to the booking. |
| ERR011 | Itinerary link format | The itinerary link is not a valid URL. |
| ERR012 | TXN currency selected is not available to this account | The transaction currency listed as a parameter in the request is not supported for this account in Roam. |
| ERR013 | Refresh rates with proceeding | The booking FX rates cannot be refreshed as it is marked as proceeding. |
| ERR014 | Proceeding with invalid rates | The booking cannot be marked as proceeding as FX rates are invalid. |
| ERR015 | Charge due date in the past | The charge due date cannot be set in the past. |
| ERR016 | Negative charge type mismatch | The charge type can only be Refund or Credit when the amount is negative. |
| ERR017 | Refund without spot contract | The refund due date cannot be set more than 7 days in the future. |
| ERR018 | Forward contracts are not available to this account | The charge due date cannot be set more than 7 days in the future as this feature is not supported for this account in Roam. |
| ERR019 | Charge amount zero | The charge amount cannot be zero when creating a charge. |
| ERR020 | Supplier payment without beneficiary | The beneficiary id listed as a parameter in the request is not related to this account in Roam or does not match the BSE currency of the charge. |
| ERR021 | BSE currency selected is not available to this account | The base currency listed as a parameter in the request is not supported for this account in Roam. |
| ERR022 | Charge edit with proceeding | The charge cannot be edited as the booking is marked as proceeding. |
| ERR023 | Charge edit with invalid rates | The charge cannot be edited as booking rates are invalid. |
| ERR024 | Charge booked | The charge due date cannot be edited as it has already been booked in. |
| ERR025 | Supplier assigned | The charge supplier cannot be edited as it has already been assigned for payout. |
| ERR026 | Charge completed | The charge cannot be edited as it has been completed. |
| ERR027 | Charge type not available | The charge type is not available to this account. |

---

## 9. Implementation Notes for AI Coding Agents

When building an integration from this document:

- **Two separate API keys** are required (Booking, Charge) — do not assume a shared key. Store both as separate secrets/env vars, e.g. `ROAM_BOOKING_API_KEY`, `ROAM_CHARGE_API_KEY`.
- **All operations are `POST`**, including reads (`getdetails`, `getcharges`, `getpayments`). There are no `GET` endpoints.
- Use the **sandbox base URLs** during development; switch to production URLs only via environment/config, never hardcode both.
- **Idempotency:** `Quote_Reference` must be globally unique — generate it from your own order ID rather than letting users free-type it, to avoid `ERR005`.
- **`Account_Id`, `Consultant_Email`, and `Beneficiary_N_Id` cannot be resolved in code** — see [§6.4.1](#641-before-you-make-a-call--required-setup-values). All three are onboarding-time values exchanged with Roam's technical team, not something to look up, generate, or validate dynamically. Store confirmed values in config/secrets alongside your API keys before writing or testing any call.
- **State machine awareness:** many mutations are gated by `Proceeding`/`Confirmed`/`Booked`/`Completed` flags (see §6.1–6.2). Check current status via `GetBookingDetails`/`GetChargeDetails` before attempting an update that could hit `ERR006`, `ERR013`, `ERR022`–`ERR026`.
- **Webhook handler** should: verify `x-signature`, return `200` immediately, then process asynchronously (e.g. enqueue a job), and de-duplicate using the event's unique identifier since delivery is at-least-once and can be delayed by several minutes.
- **Currency fields** are distinct: `TXN_Currency`/`TXN_Total` (traveller-facing) vs. `BSE_Currency`/`BSE_Total` (your business's invoicing/payout currency) — do not conflate them in code or UI.
- Test end-to-end with the [sandbox test payment flow](#66-sandbox-test-payment-flow) using the provided test card before going live.
