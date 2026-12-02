# Roam v3API Integration Guide

> **Purpose of this document:** This is a reference for integrating with the Roam v3 Account, Booking, and Charge APIs and Webhook Events. It is written so that it can be handed to an AI coding assistant (e.g. Claude Code). All endpoints, parameters, statuses, error codes, and event payloads below are drawn from Roam's v3 developer documentation: the integration guide, the Account, Booking and Charge API specifications, and the webhook events documentation.

---

## 1. Overview

Welcome to the Roam API.

This is built on modern REST principles and designed to give developers a clear, consistent, and flexible way to embed payment and financial workflows directly into their applications.

The unified API provides access to a broad suite of capabilities, including booking management, multi-currency invoicing, and payment reconciliation—all through a single integration layer. A secure sandbox environment is available so you can build and test confidently using test data before going live in production.

This guide covers the latest release of the Roam API, v3.

### 1.1 API Components

Three APIs are provided to support your booking and payment flows. These are used in conjunction and form part of a single integration.

| Component | Purpose |
|---|---|
| **Account API** | View and manage accounts and their associated metadata. |
| **Booking API** | Create and manage bookings and their associated metadata. |
| **Charge API** | Create and manage invoices and payment schedules related to a booking. |
| **Webhook Events** | Roam uses webhooks to send notifications to your applications. |

### 1.2 Choosing the Right Endpoint

Roam separates management of accounts, booking and financial transactions. While all APIs are typically used together, each serves a distinct purpose within the lifecycle.

Use the **[Account API](#4-account-api)** to view and manage top level information used in running an account.

- `GetRates` — Fetch daily indicative account-level exchange rates.

Use the **[Booking API](#5-booking-api)** to create and manage the operational context of a booking. This includes traveller information, travel dates, quote references, consultants, itinerary links, booking status, and payment visibility. Booking services also provide access to related charges and payments within a booking.

- `CreateBooking` — Create a new booking with the provided details.
- `UpdateBooking` — Update an existing booking with the provided details.
- `GetDetails` — Retrieve details for a specific booking.
- `GetCharges` — Retrieve all charges related to a specific booking.
- `GetPayments` — Retrieve all payments related to a specific booking.

Use the **[Charge API](#6-charge-api)** to manage the financial structure of a booking. This includes creating and updating deposits, balances, refunds, payment schedules, due dates, currencies, FX conversion details, and supplier payout information.

- `CreateCharge` — Create a new charge for the specified booking.
- `UpdateCharge` — Update an existing charge with the provided details.
- `GetDetails` — Retrieve details for a specific charge.

In a typical integration flow, a booking is created first through the Booking API. One or more charges are then created against that booking through the Charge API. Travellers can view and pay against the consolidated booking through a single booking summary link. The Account API is used on an ad hoc basis as per business requirements.

This separation allows your booking and financial data to evolve independently while remaining linked as part of a single flow.

### 1.3 Event Monitoring

Roam uses webhooks to send notifications to your applications. These allow your application to respond automatically to operational and financial changes without the need for continuous polling. Use the **[Events](#8-webhooks--event-notifications)** documentation to configure and manage event notifications within your integration.

---

## 2. Environments & Base URLs

| API | Environment | Base URL |
|---|---|---|
| Account API | Sandbox | `https://rest.synatic.com/roamdev/v3api/account` |
| Account API | Production | `https://rest.synatic.com/roamprod/v3api/account` |
| Booking API | Sandbox | `https://rest.synatic.com/roamdev/v3api/booking` |
| Booking API | Production | `https://rest.synatic.com/roamprod/v3api/booking` |
| Charge API | Sandbox | `https://rest.synatic.com/roamdev/v3api/charge` |
| Charge API | Production | `https://rest.synatic.com/roamprod/v3api/charge` |

All endpoint paths below (e.g. `/create`) are relative to the appropriate base URL for the API and environment in use.

---

## 3. Authentication

Access to all Roam endpoints is authenticated using a single API key. This is issued per environment and is managed by the Roam technical team.

#### Request Header

Include your key in the request headers:

```
X-API-KEY: <your-key>
```

---

## 4. Account API

View and manage accounts and their associated metadata.

Base URL: see [Environments](#2-environments--base-urls). All operations are `POST` requests with a JSON body.

### 4.1 `POST /getrates` — GetRates

Fetch daily indicative account-level exchange rates.

**Request body**

| Field | Type | Required | Description |
|---|---|---|---|
| `Account_Id` | string | ✅ | Unique ID of the account |

```json
{
  "Account_Id": "9a1XXXXXXXXX"
}
```

**Success response (200)**

```json
{
  "success": true,
  "message": "Exchange rates have successfully been returned.",
  "currencies": {
    "ZAR": "South African Rand",
    "USD": "US Dollar",
    "SGD": "Singapore Dollar",
    "GBP": "British Pound",
    "EUR": "Euro",
    "CAD": "Canadian Dollar",
    "AUD": "Australian Dollar",
    "AED": "UAE Dirham"
  },
  "rates": {
    "USDZAR": 16.42989,
    "USDUSD": 1,
    "USDEUR": 0.87946,
    "SGDZAR": 12.7537,
    "SGDUSD": 0.75218,
    "SGDEUR": 0.68268,
    "GBPZAR": 21.69919,
    "GBPUSD": 1.27976,
    "GBPEUR": 1.16152,
    "EURZAR": 18.10245,
    "EURUSD": 1.06764,
    "EUREUR": 1,
    "CADZAR": 11.50867,
    "CADUSD": 0.67875,
    "CADEUR": 0.61604,
    "AUDZAR": 11.11581,
    "AUDUSD": 0.65558,
    "AUDEUR": 0.59501,
    "AEDZAR": 4.47376,
    "AEDUSD": 0.26385,
    "AEDEUR": 0.23947
  },
  "date": "2026-11-16"
}
```

**Error responses documented for this operation**

| Code | Message | Description |
|---|---|---|
| `ERR001` | Account not found | The account id listed as a parameter in the request is not related to an account in Roam. |
| `ERR028` | API key not authorised for account | The API key provided in the request header does not belong to the integration partner linked to this account in Roam. |

---

## 5. Booking API

Create and manage bookings and their associated metadata.

Base URL: see [Environments](#2-environments--base-urls). All operations are `POST` requests with a JSON body.

### 5.1 `POST /create` — CreateBooking

Create a new booking with the provided details.

**Request body**

| Field | Type | Required | Description |
|---|---|---|---|
| `Account_Id` | string | ✅ | Unique ID of the account |
| `Quote_Reference` | string | ✅ | Quote reference number |
| `Consultant_Username` | string | ✅ | Username of the consultant |
| `Passengers` | integer | ✅ | Number of passengers |
| `TXN_Currency` | string | ✅ | Transaction currency |
| `Travel_Start_Date` | string (`YYYY-MM-DD`) | ✅ | Start date of travel |
| `Travel_End_Date` | string (`YYYY-MM-DD`) | ✅ | End date of travel |
| `Client_First_Name` | string | ✅ | First name of the client |
| `Client_Last_Name` | string | — | Last name of the client |
| `Client_Email` | string | — | Email of the client |
| `Itinerary_Link` | string | — | Link to the itinerary |
| `Hero_Image_Link` | string | — | Booking level override for hero image to show on checkout pages |

```json
{
  "Account_Id": "9a1XXXXXXXXX",
  "Quote_Reference": "REF-12345",
  "Consultant_Username": "consultant@company.com",
  "Passengers": 3,
  "TXN_Currency": "USD",
  "Travel_Start_Date": "2026-12-01",
  "Travel_End_Date": "2026-12-10",
  "Client_First_Name": "Jane",
  "Client_Last_Name": "Bloggs",
  "Client_Email": "jane.bloggs@example.com",
  "Itinerary_Link": "https://itinerarylink.com",
  "Hero_Image_Link": "https://heroimage.com"
}
```

**Success response (200)**

```json
{
  "success": true,
  "message": "Booking has successfully been created.",
  "Booking_Id": "BKG-00101",
  "Validity_Date": "2026-10-29",
  "TXN_Currency": "USD",
  "Proceeding": true,
  "Confirmed": false,
  "Booking_Total": 0,
  "Deposit_Total": 0,
  "Balance_Total": 0,
  "Deposit_Due_Date": "2026-10-24",
  "Balance_Due_Date": "2026-11-14",
  "Funds_Received": 0,
  "Funds_Outstanding": 0,
  "Booking_Summary_Link": "https://go.roam.global/s/booking?id=ABC123XYZ789",
  "Quote_Reference": "REF-12345",
  "Consultant_Username": "consultant@company.com",
  "Client_Email": "jane.bloggs@example.com",
  "Client_First_Name": "Jane",
  "Client_Last_Name": "Bloggs",
  "Passengers": 3,
  "Travel_Start_Date": "2026-12-01",
  "Travel_End_Date": "2026-12-10",
  "Itinerary_Link": "https://itinerarylink.com",
  "Hero_Image_Link": "https://heroimage.com",
  "Record_Link": "https://partner.roam.global/s/booking/a00Pv00000FvPdo"
}
```

**Error responses documented for this operation**

| Code | Message | Description |
|---|---|---|
| `ERR001` | Account not found | The account id listed as a parameter in the request is not related to an account in Roam. |
| `ERR005` | Booking already exists | The booking Quote Reference listed as a parameter in the request needs to be unique and is already related to another booking in Roam. |
| `ERR012` | TXN currency selected is not available to this account | The transaction currency listed as a parameter in the request is not supported for this account in Roam. |

---

### 5.2 `POST /update` — UpdateBooking

Update an existing booking with the provided details.

**Request body**

| Field | Type | Required | Description |
|---|---|---|---|
| `Account_Id` | string | ✅ | Unique ID of the account |
| `Booking_Id` | string | ✅ | Unique ID of the booking |
| `Quote_Reference` | string | — | Quote reference number |
| `Consultant_Username` | string | — | Username of the consultant |
| `Passengers` | integer | — | Number of passengers |
| `TXN_Currency` | string | — | Transaction currency |
| `Travel_Start_Date` | string (`YYYY-MM-DD`) | — | Start date of travel |
| `Travel_End_Date` | string (`YYYY-MM-DD`) | — | End date of travel |
| `Client_First_Name` | string | — | First name of the client |
| `Client_Last_Name` | string | — | Last name of the client |
| `Client_Email` | string | — | Email of the client |
| `Itinerary_Link` | string | — | Link to the itinerary |
| `Hero_Image_Link` | string | — | Booking level override for hero image to show on checkout pages |
| `Proceeding` | boolean | — | Indicates if the booking is proceeding |
| `Refresh_Rates` | boolean | — | Indicates if the rates should be refreshed |
| `Force_Rate_Refresh` | boolean | — | Indicates if the rate refresh should be forced |

```json
{
  "Booking_Id": "BKG-00101",
  "Account_Id": "9a1XXXXXXXXX",
  "Quote_Reference": "REF-12345",
  "Consultant_Username": "consultant@company.com",
  "Passengers": 5,
  "TXN_Currency": "EUR",
  "Travel_Start_Date": "2026-11-15",
  "Travel_End_Date": "2026-11-30",
  "Client_First_Name": "Jane",
  "Client_Last_Name": "Bloggs",
  "Client_Email": "jane.bloggs@example.com",
  "Itinerary_Link": "https://itinerarylink.com",
  "Hero_Image_Link": "https://heroimage.com",
  "Proceeding": true,
  "Refresh_Rates": true,
  "Force_Rate_Refresh": true
}
```

**Success response (200)**

```json
{
  "success": true,
  "message": "Booking has successfully been updated.",
  "Booking_Id": "BKG-00101",
  "Validity_Date": "2026-10-29",
  "TXN_Currency": "EUR",
  "Proceeding": true,
  "Confirmed": false,
  "Booking_Total": 0,
  "Deposit_Total": 0,
  "Balance_Total": 0,
  "Deposit_Due_Date": "2026-10-24",
  "Balance_Due_Date": "2026-11-14",
  "Funds_Received": 0,
  "Funds_Outstanding": 0,
  "Booking_Summary_Link": "https://go.roam.global/s/booking?id=ABC123XYZ789",
  "Quote_Reference": "REF-12345",
  "Consultant_Username": "consultant@company.com",
  "Client_Email": "jane.bloggs@example.com",
  "Client_First_Name": "Jane",
  "Client_Last_Name": "Bloggs",
  "Passengers": 5,
  "Travel_Start_Date": "2026-11-15",
  "Travel_End_Date": "2026-11-30",
  "Itinerary_Link": "https://itinerarylink.com",
  "Hero_Image_Link": "https://heroimage.com",
  "Record_Link": "https://partner.roam.global/s/booking/a00Pv00000FvPdo"
}
```

**Error responses documented for this operation**

| Code | Message | Description |
|---|---|---|
| `ERR003` | Booking not found | The booking id listed as a parameter in the request is not related to this account in Roam. |
| `ERR006` | TXN currency update with confirmed booking | The TXN currency cannot be changed as booking has been confirmed. |
| `ERR013` | Refresh rates with proceeding | The booking FX rates cannot be refreshed as it is marked as proceeding. |

---

### 5.3 `POST /getdetails` — GetDetails

Retrieve details for a specific booking.

**Request body**

| Field | Type | Required | Description |
|---|---|---|---|
| `Account_Id` | string | ✅ | Unique ID of the account |
| `Booking_Id` | string | ✅ | Unique ID of the booking |

```json
{
  "Account_Id": "9a1XXXXXXXXX",
  "Booking_Id": "BKG-00101"
}
```

**Success response (200)**

```json
{
  "success": true,
  "message": "Booking details have successfully been returned.",
  "Booking_Id": "BKG-00101",
  "Validity_Date": "2026-10-29",
  "TXN_Currency": "USD",
  "Proceeding": true,
  "Confirmed": true,
  "Booking_Total": 1445,
  "Deposit_Total": 1295,
  "Balance_Total": 150,
  "Deposit_Due_Date": "2026-10-24",
  "Balance_Due_Date": "2026-11-14",
  "Funds_Received": 1445,
  "Funds_Outstanding": 0,
  "Booking_Summary_Link": "https://go.roam.global/s/booking?id=ABC123XYZ789",
  "Quote_Reference": "REF-12345",
  "Consultant_Username": "consultant@company.com",
  "Client_Email": "jane.bloggs@example.com",
  "Client_First_Name": "Jane",
  "Client_Last_Name": "Bloggs",
  "Passengers": 3,
  "Travel_Start_Date": "2026-12-01",
  "Travel_End_Date": "2026-12-10",
  "Itinerary_Link": "https://itinerarylink.com",
  "Hero_Image_Link": "https://heroimage.com",
  "Record_Link": "https://partner.roam.global/s/booking/a00Pv00000FvPdo",
  "Charges": [
    {
      "Charge_Id": "CHG-00101",
      "TXN_Total": 1295,
      "BSE_Total": 30000,
      "BSE_Currency": "ZAR",
      "Type": "Deposit",
      "Due_Date": "2026-10-24",
      "Beneficiary_1_Id": "BENF101",
      "Beneficiary_2_Id": "BENF102",
      "Beneficiary_3_Id": "BENF103",
      "Supplier_1_Amount": 27000,
      "Supplier_2_Amount": 2000,
      "Supplier_3_Amount": 1000,
      "Paid": true,
      "Booked": true,
      "Completed": false,
      "Paid_Out": false
    },
    {
      "Charge_Id": "CHG-00102",
      "TXN_Total": 150,
      "BSE_Total": 150,
      "BSE_Currency": "USD",
      "Type": "Balance",
      "Due_Date": "2026-11-14",
      "Beneficiary_1_Id": "BENF102",
      "Beneficiary_2_Id": "BENF103",
      "Beneficiary_3_Id": "BENF104",
      "Supplier_1_Amount": 50,
      "Supplier_2_Amount": 50,
      "Supplier_3_Amount": 50,
      "Paid": true,
      "Booked": true,
      "Completed": false,
      "Paid_Out": false
    }
  ],
  "Payments": [
    {
      "Payment_Id": "PAY-00101",
      "Received_Date": "2026-10-17",
      "Method": "Credit Card",
      "Type": "Deposit",
      "Currency": "USD",
      "Amount": 1295
    },
    {
      "Payment_Id": "PAY-00102",
      "Received_Date": "2026-10-18",
      "Method": "Bank Transfer",
      "Type": "Balance",
      "Currency": "USD",
      "Amount": 150
    }
  ]
}
```

**Error responses documented for this operation**

| Code | Message | Description |
|---|---|---|
| `ERR003` | Booking not found | The booking id listed as a parameter in the request is not related to this account in Roam. |

---

### 5.4 `POST /getcharges` — GetCharges

Retrieve all charges related to a specific booking.

**Request body**

| Field | Type | Required | Description |
|---|---|---|---|
| `Account_Id` | string | ✅ | Unique ID of the account |
| `Booking_Id` | string | ✅ | Unique ID of the booking |

```json
{
  "Account_Id": "9a1XXXXXXXXX",
  "Booking_Id": "BKG-00101"
}
```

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
      "Due_Date": "2026-10-24",
      "Beneficiary_1_Id": "BENF101",
      "Beneficiary_2_Id": "BENF102",
      "Beneficiary_3_Id": "BENF103",
      "Supplier_1_Amount": 27000,
      "Supplier_2_Amount": 2000,
      "Supplier_3_Amount": 1000,
      "Paid": true,
      "Booked": true,
      "Completed": false,
      "Paid_Out": false
    },
    {
      "Charge_Id": "CHG-00102",
      "TXN_Total": 150,
      "BSE_Total": 150,
      "BSE_Currency": "USD",
      "Type": "Balance",
      "Due_Date": "2026-11-14",
      "Beneficiary_1_Id": "BENF102",
      "Beneficiary_2_Id": "BENF103",
      "Beneficiary_3_Id": "BENF104",
      "Supplier_1_Amount": 50,
      "Supplier_2_Amount": 50,
      "Supplier_3_Amount": 50,
      "Paid": true,
      "Booked": true,
      "Completed": false,
      "Paid_Out": false
    }
  ]
}
```

**Error responses documented for this operation**

| Code | Message | Description |
|---|---|---|
| `ERR003` | Booking not found | The booking id listed as a parameter in the request is not related to this account in Roam. |

---

### 5.5 `POST /getpayments` — GetPayments

Retrieve all payments related to a specific booking.

**Request body**

| Field | Type | Required | Description |
|---|---|---|---|
| `Account_Id` | string | ✅ | Unique ID of the account |
| `Booking_Id` | string | ✅ | Unique ID of the booking |

```json
{
  "Account_Id": "9a1XXXXXXXXX",
  "Booking_Id": "BKG-00101"
}
```

**Success response (200)**

```json
{
  "success": true,
  "message": "Payment details have successfully been returned.",
  "Payments": [
    {
      "Payment_Id": "PAY-00101",
      "Received_Date": "2026-10-17",
      "Method": "Credit Card",
      "Type": "Deposit",
      "Currency": "USD",
      "Amount": 1295
    },
    {
      "Payment_Id": "PAY-00102",
      "Received_Date": "2026-10-18",
      "Method": "Bank Transfer",
      "Type": "Balance",
      "Currency": "USD",
      "Amount": 150
    }
  ]
}
```

**Error responses documented for this operation**

| Code | Message | Description |
|---|---|---|
| `ERR003` | Booking not found | The booking id listed as a parameter in the request is not related to this account in Roam. |

---

## 6. Charge API

Create and manage invoices and payment schedules related to a booking.

Base URL: see [Environments](#2-environments--base-urls). All operations are `POST` requests with a JSON body.

### 6.1 `POST /create` — CreateCharge

Create a new charge for the specified booking.

**Request body**

| Field | Type | Required | Description |
|---|---|---|---|
| `Account_Id` | string | ✅ | Unique ID of the account |
| `Booking_Id` | string | ✅ | Unique ID of the booking |
| `BSE_Amount` | number | ✅ | Amount in base currency with 2 decimal places |
| `BSE_Currency` | string | ✅ | 3-character currency code |
| `Due_Date` | string (`YYYY-MM-DD`) | ✅ | Due date for the charge |
| `Type` | string | ✅ | Type of the charge. Allowed values: `Deposit`, `Balance`, `Credit`, `Refund` |
| `Beneficiary_1_Id` | string | — | ID of the first beneficiary |
| `Beneficiary_2_Id` | string | — | ID of the second beneficiary |
| `Beneficiary_3_Id` | string | — | ID of the third beneficiary |
| `Supplier_2_Amount` | number | — | Amount for the second supplier with 2 decimal places |
| `Supplier_3_Amount` | number | — | Amount for the third supplier with 2 decimal places |
| `API_Transaction_Id` | string | — | Unique ID used for API tracking |

```json
{
  "Account_Id": "9a1XXXXXXXXX",
  "Booking_Id": "BKG-00101",
  "BSE_Amount": 1500,
  "BSE_Currency": "ZAR",
  "Due_Date": "2026-02-09",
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
  "BSE_Total": 1500,
  "BSE_Currency": "ZAR",
  "Type": "Balance",
  "Due_Date": "2026-02-09",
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

**Error responses documented for this operation**

| Code | Message | Description |
|---|---|---|
| `ERR003` | Booking not found | The booking id listed as a parameter in the request is not related to this account in Roam. |
| `ERR015` | Charge due date in the past | The charge due date cannot be set in the past. |
| `ERR021` | BSE currency selected is not available to this account | The base currency listed as a parameter in the request is not supported for this account in Roam. |

---

### 6.2 `POST /update` — UpdateCharge

Update an existing charge with the provided details.

**Request body**

| Field | Type | Required | Description |
|---|---|---|---|
| `Account_Id` | string | ✅ | Unique ID of the account |
| `Booking_Id` | string | ✅ | Unique ID of the booking |
| `Charge_Id` | string | ✅ | Unique ID of the charge |
| `BSE_Amount` | number | — | Updated amount in base currency with 2 decimal places |
| `Type` | string | — | Type of the charge. Allowed values: `Deposit`, `Balance`, `Credit`, `Refund` |
| `Due_Date` | string (`YYYY-MM-DD`) | — | New due date for the charge |
| `Beneficiary_1_Id` | string | — | ID of the first beneficiary |
| `Beneficiary_2_Id` | string | — | ID of the second beneficiary |
| `Beneficiary_3_Id` | string | — | ID of the third beneficiary |
| `Supplier_2_Amount` | number | — | Updated amount for the second supplier with 2 decimal places |
| `Supplier_3_Amount` | number | — | Updated amount for the third supplier with 2 decimal places |

```json
{
  "Account_Id": "9a1XXXXXXXXX",
  "Booking_Id": "BKG-00101",
  "Charge_Id": "CHG-00101",
  "BSE_Amount": 1600,
  "Type": "Balance"
}
```

**Success response (200)**

```json
{
  "success": true,
  "message": "Charge has successfully been updated.",
  "Charge_Id": "CHG-00101",
  "TXN_Total": 1600,
  "BSE_Total": 1600,
  "BSE_Currency": "ZAR",
  "Type": "Balance",
  "Due_Date": "2026-02-09",
  "Beneficiary_1_Id": "BENIF001",
  "Beneficiary_2_Id": "BENIF002",
  "Beneficiary_3_Id": "BENIF003",
  "Supplier_1_Amount": 1400,
  "Supplier_2_Amount": 150,
  "Supplier_3_Amount": 50,
  "Paid": false,
  "Booked": true,
  "Completed": false,
  "Paid_Out": false
}
```

**Error responses documented for this operation**

| Code | Message | Description |
|---|---|---|
| `ERR022` | Charge edit with proceeding | The charge cannot be edited as the booking is marked as proceeding. |
| `ERR024` | Charge booked | The charge due date cannot be edited as it has already been booked in. |
| `ERR025` | Supplier assigned | The charge supplier cannot be edited as it has already been assigned for payout. |
| `ERR026` | Charge completed | The charge cannot be edited as it has been completed. |

---

### 6.3 `POST /getdetails` — GetDetails

Retrieve details for a specific charge.

**Request body**

| Field | Type | Required | Description |
|---|---|---|---|
| `Account_Id` | string | ✅ | Unique ID of the account |
| `Booking_Id` | string | ✅ | Unique ID of the booking |
| `Charge_Id` | string | ✅ | Unique ID of the charge |

```json
{
  "Account_Id": "9a1XXXXXXXXX",
  "Booking_Id": "BKG-00101",
  "Charge_Id": "CHG-00101"
}
```

**Success response (200)**

```json
{
  "success": true,
  "message": "Charge details have successfully been returned.",
  "Charge_Id": "CHG-00101",
  "TXN_Total": 1500,
  "BSE_Total": 1500,
  "BSE_Currency": "ZAR",
  "Type": "Balance",
  "Due_Date": "2026-02-09",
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

**Error responses documented for this operation**

| Code | Message | Description |
|---|---|---|
| `ERR004` | Charge not found | The charge id listed as a parameter in the request is not related to this account in Roam. |

---

## 7. Data Model & Lifecycle

### 7.1 Typical Booking Lifecycle

This section describes a common end-to-end flow for a booking within Roam. Use it as a how-to guide to get started.

#### Fetch Indicative Rates

Optionally sync your account-level exchange rates into your system with `GetRates`. These are refreshed daily and can be used to provide indicative pricing in a client’s home currency before you are ready to create a booking. Rates are returned as currency pairs, for example `USDZAR` is the number of ZAR that one USD buys. Pairs run from each transaction currency to the base currencies enabled on your account, so the pairs returned are account dependent. Rates include a markup and are not reciprocal so should not be inverted to calculate the reverse pair.

#### Create a Booking

Create a booking record with `CreateBooking` to capture key information such as passenger details, travel dates, consultant name, and quote reference. This is the parent object that all subsequent charge and payment records within the booking will relate to.

Choose the transaction currency that the traveller will pay in by setting the `TXN_Currency` parameter. Add a link to a digital itinerary, which will display as a clickable button to travellers, through `Itinerary_Link`. Or override the account-level default and dynamically set a hero image for checkout pages with `Hero_Image_Link`.

#### Create Charges for the Booking

Use `CreateCharge` to define the payment schedule within a booking. The schedule is loaded through individual charges, which can be likened to invoices raised from an accounting system. Charges are represented as deposits or balances for an amount on a given date in a given base currency.

Once a charge has been added, the `BSE_Amount` is converted to a `TXN_Total` at a set exchange rate, and this amount rolls up to the booking.

#### Presenting the Booking for Payment

Share details and costs of a booking with a traveller through the `Booking_Summary_Link`. This single link will remain the same for the lifetime of a booking, and from here travellers can view quotes, make payments, and track their transaction history.

When ready to take payment, use `UpdateBooking` to set `Proceeding` from `false` to `true`. This updates the booking status from “Quote” to “Proceeding” and opens the payment gateway.

Once the first payment has been received, the Booking will be “Confirmed”. This guarantees the exchange rates for all charges that have already been created, essentially locking in the amount that a traveller will pay in their `TXN_Currency` irrespective of market movement.

#### Understanding Validity Dates

When a booking is created, the `Validity_Date` parameter will be set in the future, dependent on account settings, but is typically 7 days from the creation date. This is the period during which quoted exchange rates in a booking are valid. Rates are left unchanged for this extended period to give travellers time to review a quote without it changing day-to-day due to market movements. A booking will only be “Confirmed” if a payment is received against it while rates are valid.

In order to take this payment, `Proceeding` can only be set to `true` if a booking has a `Validity_Date` greater than or equal to today. If not, use `UpdateBooking` to set a combination of `Refresh_Rates` and `Force_Rate_Refresh`. This will refresh the underlying exchange rates in all unbooked charges and move the date into the future.

Refer to potential refresh options below. Note that in all cases `Proceeding` can be set to `true` at the same time as these fields in a single call.

| Validity Date | Refresh_Rates | Force_Rate_Refresh | Description |
|---|---|---|---|
| In past | `true` | `false` | Rates refreshed and validity date moved to the future |
| In future | `true` | `false` | Rates will not refresh and validity date will not update as booking is already valid |
| In future | `true` | `true` | Even though booking is valid, rates will be forced to refresh and validity date updated to the latest possible date. Use this if wanting to give a traveller more time to consider a quote. |
| Either | `false` | `true` | No action taken as rate refresh trigger not set |

#### Adding an Amendment Charge

To add an amendment charge, set `Proceeding` to `false`. If the booking is invalid, this will automatically refresh rates, but will not affect the exchange rate for charges that already have “Booked” status.

Once your changes have been made, set `Proceeding` to `true` to confirm the details and reopen the gateway.

#### Booking Statuses

As a booking progresses through its lifecycle, the values of the `Proceeding` and `Confirmed` parameters determine its status.

| Status | Proceeding | Confirmed | Description |
|---|---|---|---|
| Quote | `false` | `false` | Charges can be added and details updated. Travellers cannot make payment as the gateway is closed. |
| Proceeding | `true` | `false` | No charges can be added or updated. Travellers can make payment through the gateway. |
| Confirmed | `true` | `true` | Payment has been received and the transaction currency cannot be changed. Charge exchange rates have been guaranteed. Travellers can make payments through the gateway. |
| Amending | `false` | `true` | The confirmed booking has been reopened for amendments. Travellers cannot make payment as the gateway is closed. |

#### Charge Statuses

As a charge progresses through its lifecycle, the values of the `Booked`, `Completed`, and `Paid_Out` parameters determine its status. To make any changes to a charge, `Proceeding` must be set to `false` at the booking level.

| Status | Booked | Completed | Paid_Out | Description |
|---|---|---|---|---|
| Open | `false` | `false` | `false` | Any charge details can be updated. |
| Booked | `true` | `false` | `false` | Exchange rates have been booked in. Due date cannot be updated, but all other details can. |
| Completed | `true` | `true` | `false` | The FX conversion from transaction to base currency has been completed. Only supplier payment details can be updated. |

The `Paid` parameter on a charge indicates if sufficient payments have been received against the booking to fund the charge. Funds are applied to charges in the order of their due date from oldest to most recent.

#### Monitoring Bookings & Charges

Once created, field values on bookings and charges can be updated by Roam as your booking progresses.

Configure webhook notifications for booking and charge **[events](#8-webhooks--event-notifications)** to be notified when this occurs.

#### Reconciling Payments

Payments are allocated to a booking as they are received. Note that payments are always denominated in the transaction currency of a booking and will be applied to a charge based on the due date of that charge.

Configure webhook notifications for payment **[events](#8-webhooks--event-notifications)** to be notified when this occurs.

### 7.2 Key Parameters

Understanding these parameters is central to managing bookings through Roam.

#### Account Parameters

- `Account_Id` — The id of your Roam account. This is used in authentication flows and the technical team will share this id once your account has been set-up.

#### Booking Parameters

- `TXN_Currency` — The currency, set at booking level, that a traveller will use to make inward payment to Roam. If available, this should be set to the preferred currency of the traveller’s region. Supported values: USD, AUD, GBP, EUR, CAD, SGD, AED.
- `Quote_Reference` — The internal reference number of the booking from your CRM. This must be unique across the Roam platform and will be used in payout reports for ease of tracking.
- `Consultant_Username` — The username of the sales consultant listed in a booking. This must match the value stored on the Roam platform.

#### Charge Parameters

- `BSE_Currency` — The currency, set at charge level, that your business raises invoices in. These typically align to the underlying currencies of the services being sold. Roam will pay out in this currency to your nominated bank account. Supported values: ZAR, USD, EUR, GBP.
- `Due_Date` — The due date displayed to travellers for when a charge is due to be paid. If funds are received before this date, the charge will only be completed on the due date.
- `"Beneficiary_n_Id"` — The id of your bank account beneficiary as stored on the Roam platform. Optionally used to programmatically route payments to specific accounts, up to 3 beneficiaries of the same currency can be set per charge (n=1,2,3). If no beneficiary is set, the default beneficiary will be set in `Beneficiary_1_Id`. The technical team will share beneficiary ids once your account has been set-up.

### 7.3 Making a Test Payment

The following flow can be used to test traveller payments within the sandbox environment.

1. Create a test booking and add a charge

    Use `CreateBooking` to create a booking using dummy details.

    Then use `CreateCharge` to add at least one charge with a near-term due date to the booking. This creates the payable amount presented to the traveller during checkout.

2. Run `UpdateBooking` and set `Proceeding = true`

    This changes the booking status from “Quote” to “Proceeding” and opens the payment gateway. Until this update is made, travellers will not be able to access payment functionality.

3. Open the `Booking_Summary_Link`

    This is the traveller-facing booking summary page returned from the booking response and is the same link shared with travellers or embedded within your application.

4. Click the "Pay Now" button

    This will redirect the traveller to the payment gateway where payment can be made by card or bank transfer.

    For testing, only card payments will be reconciled to a booking.

5. Complete the checkout flow

    The email address displayed during checkout is taken from `Client_Email`.

    For testing purposes, this should be set to an internal email address before initiating payment. We recommend populating `Client_Email` during `CreateBooking` or `UpdateBooking`.

6. Use the following test card details

    | Field | Value |
    |---|---|
    | Card Number | `4035501000000008` |
    | Expiry Date | Any future date |
    | CVC | Any 3 digits |

7. Confirm successful payment

    Once payment is complete:

    - A success screen will be shown in the checkout flow
    - A confirmation email will be sent to the `Client_Email`
    - A payment event notification will be sent to your webhook endpoint
    - The booking will be confirmed and a payment will be reconciled against the booking
    - The `Booking_Summary_Link` will reflect the reconciled payment after page refresh

---

## 8. Webhooks / Event Notifications

### 8.1 Overview

Roam uses webhooks to send notifications to your applications.

Webhook notifications allow your systems to respond automatically to operational and financial events without the need for continuous polling. All webhook events are delivered as HTTP `POST` requests containing a JSON payload representing the latest state of the affected record at the time the event was emitted.

### 8.2 Configuration

To configure webhook notifications, the following information must be provided to Roam:

| Parameter | Description |
|---|---|
| Webhook Endpoint URL | The HTTPS endpoint where Roam should deliver webhook events |
| Webhook Secret Key | A secret key that Roam includes in the `x-api-key` header of every webhook request |

The webhook secret key is provided by your system and securely stored within the Roam platform. It is included exactly as provided, in the `x-api-key` header of every webhook request, so you can verify the request source.

All webhook deliveries are sent to a single configured endpoint.

### 8.3 Webhook Delivery

Webhooks are delivered as HTTP `POST` requests with a JSON request body. Each event is sent once with Roam monitoring deliveries.

Your endpoint must:

- Accept inbound HTTPS `POST` requests
- Return an HTTP `200 OK` response to acknowledge successful receipt before performing asynchronous business logic

The following headers are included:

| Header | Description |
|---|---|
| `Content-Type` | Always `application/json` |
| `x-api-key` | Webhook secret key, exactly as provided |
| `x-roam-event-id` | Unique identifier of the event. Matches `Event_Id` in the payload |
| `x-roam-event-type` | The type of record the event relates to, for example `Booking` |
| `x-roam-operation` | The operation that triggered the event, for example `Updated` |
| `x-roam-timestamp` | The time the event was emitted, in ISO 8601 UTC. Matches `Event_Time` in the payload |

Deliveries are asynchronous and may be delayed by several minutes while related processing and calculations are completed within the platform. Each webhook also contains a unique event identifier to support idempotent processing and duplicate handling within your application.

### 8.4 Security Verification

Webhook requests include a shared secret in the `x-api-key` header to allow verification that the request originated from Roam.

All webhook requests are delivered over HTTPS and the `x-api-key` header value should be compared to your stored webhook secret before processing JSON payloads.

### 8.5 Event Types

Roam publishes webhook events for bookings, charges, and payments. All event types are delivered to the same configured webhook endpoint.

| Event | `x-roam-event-type` | `x-roam-operation` | Description |
|---|---|---|---|
| `booking.updated` | `Booking` | `Updated` | Emitted when a booking record is updated |
| `charge.updated` | `Charge` | `Updated` | Emitted when a charge record is updated |
| `payment.created` | `Payment` | `Created` | Emitted when a payment record is created |
| `payment.updated` | `Payment` | `Updated` | Emitted when a payment record is updated |

### 8.6 Event Payloads

Webhook payloads contain the latest state of the affected record at the time the event was emitted.

Payloads are delivered as JSON within the request body. It is recommended treating webhook payloads as the source of truth for the event at the time it was published.

The following examples show representative payloads for each event type.

#### Booking Event Example

```json
{
  "Event_Time": "2026-05-28T13:59:27.342Z",
  "Event_Id": "63650fd4-c91d-468b-b78e-1d7f76cf3eac",
  "Account_Id": "9a1XXXXXXXXX",
  "Booking_Id": "BKG-10248",
  "Record_Link": "https://partner.roam.global/booking/BKG-10248",
  "Hero_Image_Link": "https://heroimage.com",
  "Itinerary_Link": null,
  "Travel_End_Date": "2026-09-18",
  "Travel_Start_Date": "2026-09-05",
  "Passengers": 2,
  "Client_Last_Name": "Walker",
  "Client_First_Name": "Emma",
  "Client_Email": "emma.walker@example.com",
  "Consultant_Username": "consultant@company.com",
  "Quote_Reference": "Q-20260905",
  "Booking_Summary_Link": "https://partner.roam.global/summary/SMRY-10248",
  "Funds_Outstanding": 1850,
  "Funds_Received": 550,
  "Balance_Due_Date": "2026-08-15",
  "Deposit_Due_Date": "2026-06-01",
  "Balance_Total": 1850,
  "Deposit_Total": 550,
  "Booking_Total": 2400,
  "Confirmed": true,
  "Proceeding": true,
  "TXN_Currency": "USD",
  "Validity_Date": "2026-06-01",
  "message": "Booking has successfully been updated.",
  "success": true
}
```

#### Charge Event Example

```json
{
  "Event_Time": "2026-05-28T13:58:09.873Z",
  "Event_Id": "1578a70e-352d-4ab5-9d21-2b974d41652e",
  "Account_Id": "9a1XXXXXXXXX",
  "Booking_Id": "BKG-10248",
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
  "Quote_Reference": "Q-20260905",
  "Charge_Id": "CHG-20814",
  "message": "Charge has successfully been updated.",
  "success": true
}
```

#### Payment Event Example

```json
{
  "Event_Time": "2026-05-28T13:57:21.604Z",
  "Event_Id": "494c8fb6-12d6-4236-a90c-cc84d279040d",
  "Account_Id": "9a1XXXXXXXXX",
  "Booking_Id": "BKG-10248",
  "Amount": 550,
  "Currency": "USD",
  "Type": "Deposit",
  "Method": "Bank Transfer",
  "Received_Date": "2026-05-28",
  "Quote_Reference": "Q-20260905",
  "Payment_Id": "PMT-48372",
  "message": "Payment has successfully been created.",
  "success": true
}
```

---

## 9. Error Codes

All API errors returned include a standardised error code, message and description to help identify and resolve issues consistently across all services.

For example:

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
| ERR002 | Consultant not found | The consultant username listed as a parameter in the request is not related to this account in Roam. |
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
| ERR028 | API key not authorised for account | The API key provided in the request header does not belong to the integration partner linked to this account in Roam. |
| ERR029 | Account not active | The account id listed as a parameter in the request is not active. |
| ERR030 | Hero image link format | The hero image link is not a valid URL. |

---

## 10. Operations at a Glance

| API | Operation | Method and path | Description |
|---|---|---|---|
| Account | `GetRates` | `POST /getrates` | Fetch daily indicative account-level exchange rates. |
| Booking | `CreateBooking` | `POST /create` | Create a new booking with the provided details. |
| Booking | `UpdateBooking` | `POST /update` | Update an existing booking with the provided details. |
| Booking | `GetDetails` | `POST /getdetails` | Retrieve details for a specific booking. |
| Booking | `GetCharges` | `POST /getcharges` | Retrieve all charges related to a specific booking. |
| Booking | `GetPayments` | `POST /getpayments` | Retrieve all payments related to a specific booking. |
| Charge | `CreateCharge` | `POST /create` | Create a new charge for the specified booking. |
| Charge | `UpdateCharge` | `POST /update` | Update an existing charge with the provided details. |
| Charge | `GetDetails` | `POST /getdetails` | Retrieve details for a specific charge. |
