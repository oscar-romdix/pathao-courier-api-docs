# Pathao Courier Merchant Developer API Documentation

> **Source:** `https://merchant.pathao.com/courier/developer-api`
> **Extracted:** 2026-11-27

---

## Table of Contents

- [Overview](#overview)
- [Environments & Credentials](#environments--credentials)
  - [Merchant API Credentials (Live)](#merchant-api-credentials-live)
  - [Sandbox / Test Environment Credentials](#sandbox--test-environment-credentials)
  - [Production / Live Environment](#production--live-environment)
- [Endpoints Quick Reference](#endpoints-quick-reference)
- [API Endpoints](#api-endpoints)
  - [1. Issue an Access Token](#1-issue-an-access-token)
  - [2. Issue an Access Token from Refresh Token](#2-issue-an-access-token-from-refresh-token)
  - [3. Create a New Store](#3-create-a-new-store)
  - [4. Create a New Order](#4-create-a-new-order)
  - [5. Create a Bulk Order](#5-create-a-bulk-order)
  - [6. Get Order Short Info](#6-get-order-short-info)
  - [7. Get List of Cities](#7-get-list-of-cities)
  - [8. Get Zones Inside a Particular City](#8-get-zones-inside-a-particular-city)
  - [9. Get Areas Inside a Particular Zone](#9-get-areas-inside-a-particular-zone)
  - [10. Price Calculation API](#10-price-calculation-api)
  - [11. Get Merchant Store Info](#11-get-merchant-store-info)
- [Webhook Integration](#webhook-integration)
  - [Setup & Verification Requirements](#setup--verification-requirements)
  - [Webhook Configuration Form Fields](#webhook-configuration-form-fields)
  - [Webhook Headers](#webhook-headers)
  - [Event Validation Rules](#event-validation-rules)
  - [Webhook Events & Sample Payloads (All 24 Events)](#webhook-events--sample-payloads-all-24-events)
- [Plugins and Tools](#plugins-and-tools)

---

## Overview

Pathao API uses **OAuth 2.0**. The basic integration flow involves two main steps:
1. Send a request to issue an access token and store it in your database (or another persistent store) for future use.
2. Use the saved access token in the `Authorization: Bearer {{access_token}}` header for subsequent requests (such as creating orders, checking prices, or fetching locations).

Sandbox/Test Environment credentials are provided for development and testing. For Production/Live integration, use your Live Credentials from the **Merchant API Credentials** section in the Merchant Panel.

---

## Environments & Credentials

### Merchant API Credentials (Live)

Available in the Pathao Merchant Panel under **Developer's API → Merchant API Credentials**:
- **Client ID:** *(Merchant-specific; copy from your Merchant Panel)*
- **Client Secret:** *(Merchant-specific; copy from your Merchant Panel)*

### Sandbox / Test Environment Credentials

| Field name | Value |
|---|---|
| `base_url` | `https://courier-api-sandbox.pathao.com` |
| `client_id` | `7N1aMJQbWm` |
| `client_secret` | `wRcaibZkUdSNz2EI9ZyuXLlNrnAv0TdPUPXMnD39` |
| `username` | `test@pathao.com` |
| `password` | `lovePathao` |
| `grant_type` | `password` |

### Production / Live Environment

| Field name | Description |
|---|---|
| `base_url` | `https://api-hermes.pathao.com` |
| `client_id` | Copy `client_id` from the Merchant API Credentials section in the Merchant Panel. |
| `client_secret` | Copy `client_secret` from the Merchant API Credentials section in the Merchant Panel. |

---

## Endpoints Quick Reference

| # | Name | Method | Path | Auth Required |
|---|---|---|---|---|
| 1 | Issue an Access Token | `POST` | `/aladdin/api/v1/issue-token` | No |
| 2 | Issue an Access Token from Refresh Token | `POST` | `/aladdin/api/v1/issue-token` | No |
| 3 | Create a New Store | `POST` | `/aladdin/api/v1/stores` | Bearer Token |
| 4 | Create a New Order | `POST` | `/aladdin/api/v1/orders` | Bearer Token |
| 5 | Create a Bulk Order | `POST` | `/aladdin/api/v1/orders/bulk` | Bearer Token |
| 6 | Get Order Short Info | `GET` | `/aladdin/api/v1/orders/{{consignment_id}}/info` | Bearer Token |
| 7 | Get List of Cities | `GET` | `/aladdin/api/v1/city-list` | Bearer Token |
| 8 | Get zones inside a particular city | `GET` | `/aladdin/api/v1/cities/{{city_id}}/zone-list` | Bearer Token |
| 9 | Get areas inside a particular zone | `GET` | `/aladdin/api/v1/zones/{{zone_id}}/area-list` | Bearer Token |
| 10 | Price Calculation Api | `POST` | `/aladdin/api/v1/merchant/price-plan` | Bearer Token |
| 11 | Get Merchant Store Info | `GET` | `/aladdin/api/v1/stores` | Bearer Token |

---

## API Endpoints

### 1. Issue an Access Token

- **Method:** `POST`
- **Endpoint:** `/aladdin/api/v1/issue-token`
- **Description:** For any kind of access to the Pathao Courier Merchant API, you need to issue an access token first. This token will be used to authenticate your API requests.

**Sample Request (cURL)**

```bash
curl --location '{{base_url}}/aladdin/api/v1/issue-token' \
  --header 'Content-Type: application/json' \
  --data-raw '{
   "client_id": "{{client_id}}",
   "client_secret": "{{client_secret}}",
   "grant_type": "password",
   "username": "{{your_email}}",
   "password": "{{your_password}}"
  }'
```

**Request Parameters**

| Field name | Field type | Required | Description |
|---|---|---|---|
| `client_id` | string | Yes | Test/Production environment Client Id. |
| `client_secret` | string | Yes | Test/Production environment Client Secret. |
| `grant_type` | string | Yes | Must use grant type `password` for issue token api. |
| `username` | string | Yes | Test environment/your login email address. |
| `password` | string | Yes | Test environment/your login password. |

**Success Response: Status Code `200`**

```json
{
  "token_type": "Bearer",
  "expires_in": 432000,
  "access_token": "ISSUED_ACCESS_TOKEN",
  "refresh_token": "ISSUED_REFRESH_TOKEN"
}
```

**Response Data**

| Field name | Field type | Optional | Description |
|---|---|---|---|
| `token_type` | string | No | It will always be `Bearer`. |
| `expires_in` | integer | No | Token expiry time in seconds. |
| `access_token` | string | No | Your Authenticated token for making API calls. |
| `refresh_token` | string | No | Your refresh token for regenerating access token. |

---

### 2. Issue an Access Token from Refresh Token

- **Method:** `POST`
- **Endpoint:** `/aladdin/api/v1/issue-token`
- **Description:** In order to generate a new access token, you can use the refresh token to obtain a new access token.

**Sample Request (cURL)**

```bash
curl --location '{{base_url}}/aladdin/api/v1/issue-token' \
  --header 'Content-Type: application/json' \
  --data '{
   "client_id": "{{your_client_id}}",
   "client_secret": "{{client_secret}}",
   "grant_type": "refresh_token",
   "refresh_token": "ISSUED_REFRESH_TOKEN"
  }'
```

**Request Parameters**

| Field name | Field type | Required | Description |
|---|---|---|---|
| `client_id` | string | Yes | Your Client Id generated by Pathao Courier. |
| `client_secret` | string | Yes | Your Client Secret generated by Pathao Courier. |
| `grant_type` | string | Yes | Must use grant type `refresh_token` for refresh token api. |
| `refresh_token` | string | Yes | Provide your refresh token in order to generate `access_token`. |

**Success Response: Status Code `200`**

```json
{
  "token_type": "Bearer",
  "expires_in": 432000,
  "access_token": "ISSUED_ACCESS_TOKEN",
  "refresh_token": "ISSUED_REFRESH_TOKEN"
}
```

**Response Data**

| Field name | Field type | Optional | Description |
|---|---|---|---|
| `token_type` | string | No | Your access token type. |
| `expires_in` | integer | No | Token expiry time in seconds. |
| `access_token` | string | No | Your Authenticated token for making API calls. |
| `refresh_token` | string | No | Your refresh token for regenerating access token. |

---

### 3. Create a New Store

- **Method:** `POST`
- **Endpoint:** `/aladdin/api/v1/stores`
- **Description:** To create a Store in Pathao Courier Merchant API, you need to provide the required information. The API will return a success response with the created store details.

**Sample Request (cURL)**

```bash
curl --location '{{base_url}}/aladdin/api/v1/stores' \
  --header 'Content-Type: application/json' \
  --header 'Authorization: Bearer {{access_token}}' \
  --data '{
   "name": "Demo Store",
   "contact_name": "Test Merchant",
   "contact_number": "017XXXXXXXX",
   "secondary_contact": "015XXXXXXXX",
   "otp_number": "017XXXXXXXX",
   "address": "House 123, Road 4, Sector 10, Uttara, Dhaka-1230, Bangladesh",
   "city_id": {{city_id}},
   "zone_id": {{zone_id}},
   "area_id": {{area_id}}
  }'
```

**Request Parameters**

| Field name | Field type | Required | Description |
|---|---|---|---|
| `name` | string | Yes | Name of the store. Store name length should be between `3` to `50` characters. |
| `contact_name` | string | Yes | Contact person of the store needed for issue-related communication. Contact person name length should be between `3` to `50` characters. |
| `contact_number` | string | Yes | Store contact person phone number. Contact number length should be `11` characters. |
| `secondary_contact` | string | No | Store contact person secondary phone number. Secondary contact number length should be `11` characters. This field is optional. |
| `otp_number` | string | No | OTP for orders from this store will be sent to this number. |
| `address` | string | Yes | Merchant Store address. Address length should be between `15` to `120` characters. |
| `city_id` | integer | Yes | Recipient `city_id` (store city ID). |
| `zone_id` | integer | Yes | Recipient `zone_id` (store zone ID). |
| `area_id` | integer | Yes | Recipient `area_id` (store area ID). |

**Success Response: Status Code `200`**

```json
{
  "message": "Store created successfully, Please wait one hour for approval.",
  "type": "success",
  "code": 200,
  "data": {
    "store_name": "Demo Store"
  }
}
```

**Response Data**

| Field name | Field type | Optional | Description |
|---|---|---|---|
| `store_name` | string | No | The name of the store that you created. |

---

### 4. Create a New Order

- **Method:** `POST`
- **Endpoint:** `/aladdin/api/v1/orders`
- **Description:** To create a New order in Pathao Courier Merchant API, you need to provide the required information. The API will return a success response with the created order details.

**Sample Request (cURL)**

```bash
curl --location '{{base_url}}/aladdin/api/v1/orders' \
  --header 'Content-Type: application/json' \
  --header 'Authorization: Bearer {{access_token}}' \
  --data '{
   "store_id": {{merchant_store_id}},
   "merchant_order_id": "{{merchant_order_id}}",
   "recipient_name": "Demo Recipient",
   "recipient_phone": "017XXXXXXXX",
   "recipient_address": "House 123, Road 4, Sector 10, Uttara, Dhaka-1230, Bangladesh",
   "delivery_type": 48,
   "item_type": 2,
   "special_instruction": "Need to Delivery before 5 PM",
   "item_quantity": 1,
   "item_weight": "0.5",
   "item_description": "this is a Cloth item, price- 3000",
   "amount_to_collect": 900
  }'
```

**Request Parameters**

| Field name | Field type | Required | Description |
|---|---|---|---|
| `store_id` | integer | Yes | `store_id` is provided by the merchant and not changeable. This store ID will set the pickup location of the order according to the location of the store. |
| `merchant_order_id` | string | No | Optional parameter, merchant order info/tracking id. |
| `recipient_name` | string | Yes | Parcel receiver's name. Name length should be between `3` to `100` characters. |
| `recipient_phone` | string | Yes | Parcel receiver's contact number. Recipient phone length should be `11` characters. |
| `recipient_secondary_phone` | string | No | Parcel receiver's secondary contact number. Recipient secondary phone length should be `11` characters. This field is optional. |
| `recipient_address` | string | Yes | Parcel receiver's full address. Address length should be between `10` to `220` characters. |
| `recipient_city` | integer | No | Parcel receiver's `city_id`. This is an optional parameter, so do not send a `null` value. If not included in the request payload, Pathao's system will populate it automatically based on the `recipient_address` provided. |
| `recipient_zone` | integer | No | Parcel receiver's `zone_id`. This is an optional parameter, so do not send a `null` value. If not included in the request payload, Pathao's system will populate it automatically based on the `recipient_address` provided. |
| `recipient_area` | integer | No | Parcel receiver's `area_id`. This is an optional parameter. If not included in the request payload, Pathao's system will populate it automatically based on the `recipient_address` provided. |
| `delivery_type` | integer | Yes | `48` for Normal Delivery, `12` for On Demand Delivery. |
| `item_type` | integer | Yes | `1` for Document, `2` for Parcel. |
| `special_instruction` | string | No | Any special instruction you may want to provide. |
| `item_quantity` | integer | Yes | Quantity of your parcels. |
| `item_weight` | float | Yes | Minimum `0.5` KG to Maximum `10` kg. Weight of your parcel in kg. |
| `item_description` | string | No | Description of your parcel. |
| `amount_to_collect` | integer | Yes | Recipient Payable Amount (collectible COD amount from the customer). Default should be `0` in case of NON Cash-On-Delivery (COD). |

**Success Response: Status Code `200`**

```json
{
  "message": "Order Created Successfully",
  "type": "success",
  "code": 200,
  "data": {
    "consignment_id": "{{ORDER_CONSIGNMENT_ID}}",
    "merchant_order_id": "{{merchant_order_id}}",
    "order_status": "Pending",
    "delivery_fee": 80
  }
}
```

**Response Data**

| Field name | Field type | Optional | Description |
|---|---|---|---|
| `consignment_id` | string | No | A unique identifier for the consignment. |
| `merchant_order_id` | string | Yes | The order id you provided to keep track of your order. |
| `order_status` | string | No | Your current order status. |
| `delivery_fee` | number | No | Your parcel delivery fee. |

---

### 5. Create a Bulk Order

- **Method:** `POST`
- **Endpoint:** `/aladdin/api/v1/orders/bulk`
- **Description:** To create multiple orders at a time in Pathao Courier Merchant API, provide an array of order objects. The API will return an accepted status for asynchronous bulk creation.

**Sample Request (cURL)**

```bash
curl --location '{{base_url}}/aladdin/api/v1/orders/bulk' \
  --header 'Content-Type: application/json; charset=UTF-8' \
  --header 'Authorization: Bearer {{access_token}}' \
  --data '{
    "orders": [
     {
      "store_id": {{merchant_store_id}},
      "merchant_order_id": "{{merchant_order_id}}",
      "recipient_name": "Demo Recipient One",
      "recipient_phone": "017XXXXXXXX",
      "recipient_address": "House 123, Road 4, Sector 10, Uttara, Dhaka-1230, Bangladesh",
      "delivery_type": 48,
      "item_type": 2,
      "special_instruction": "Do not put water",
      "item_quantity": 2,
      "item_weight": "0.5",
      "amount_to_collect": 100,
      "item_description": "This is a Cloth item, price- 3000"
     },
     {
      "store_id": {{merchant_store_id}},
      "merchant_order_id": "{{merchant_order_id}}",
      "recipient_name": "Demo Recipient Two",
      "recipient_phone": "015XXXXXXXX",
      "recipient_address": "House 3, Road 14, Dhanmondi, Dhaka-1205, Bangladesh",
      "delivery_type": 48,
      "item_type": 2,
      "special_instruction": "Deliver before 5 pm",
      "item_quantity": 1,
      "item_weight": "0.5",
      "amount_to_collect": 200,
      "item_description": "Food Item, Price 1000"
     }
    ]
   }'
```

**Request Parameters**

| Field name | Field type | Required | Description |
|---|---|---|---|
| `orders` | array of order objects | Yes | An array of order objects to send within the request body. |

**Order Object Fields**

| Field name | Field type | Required | Description |
|---|---|---|---|
| `store_id` | integer | Yes | `store_id` is provided by the merchant and not changeable. This store ID will set the pickup location of the order according to the location of the store. |
| `merchant_order_id` | string | No | Optional parameter, merchant order info/tracking id. |
| `recipient_name` | string | Yes | Parcel receiver's name. Name length should be between `3` to `100` characters. |
| `recipient_phone` | string | Yes | Parcel receiver's contact number. Recipient phone length should be `11` characters. |
| `recipient_secondary_phone` | string | No | Parcel receiver's secondary contact number. Recipient secondary phone length should be `11` characters. This field is optional. |
| `recipient_address` | string | Yes | Parcel receiver's full address. Address length should be between `10` to `220` characters. |
| `recipient_city` | integer | No | Parcel receiver's `city_id`. Optional; do not send `null`. Auto-populated from `recipient_address` if omitted. |
| `recipient_zone` | integer | No | Parcel receiver's `zone_id`. Optional; do not send `null`. Auto-populated from `recipient_address` if omitted. |
| `recipient_area` | integer | No | Parcel receiver's `area_id`. Optional. Auto-populated from `recipient_address` if omitted. |
| `delivery_type` | integer | Yes | `48` for Normal Delivery, `12` for On Demand Delivery. |
| `item_type` | integer | Yes | `1` for Document, `2` for Parcel. |
| `special_instruction` | string | No | Any special instruction you may want to provide. |
| `item_quantity` | integer | Yes | Quantity of your parcels. |
| `item_weight` | float | Yes | Minimum `0.5` KG to Maximum `10` kg. Weight of your parcel in kg. |
| `item_description` | string | No | Description of your parcel. |
| `amount_to_collect` | integer | Yes | Recipient Payable Amount (collectible COD amount from the customer). Default should be `0` in case of NON Cash-On-Delivery (COD). |

**Success Response: Status Code `202`**

```json
{
  "message": "Your bulk order creation request is accepted,<br> please wait some time to complete order creation.",
  "type": "success",
  "code": 202,
  "data": true
}
```

**Response Data**

| Field name | Field type | Optional | Description |
|---|---|---|---|
| `code` | integer | No | HTTP response code for bulk order creation. |
| `data` | boolean | Yes | `true` if bulk order creation is accepted. |

---

### 6. Get Order Short Info

- **Method:** `GET`
- **Endpoint:** `/aladdin/api/v1/orders/{{consignment_id}}/info`
- **Description:** Get a short summary of your specific order.

**Sample Request (cURL)**

```bash
curl --location '{{base_url}}/aladdin/api/v1/orders/{{consignment_id}}/info' \
  --header 'Authorization: Bearer {{access_token}}' \
  --data ''
```

**Request Parameters (Path)**

| Field name | Field type | Required | Description |
|---|---|---|---|
| `consignment_id` | string | Yes | Unique ID used to identify the consignment. |

**Success Response: Status Code `200`**

```json
{
  "message": "Order info",
  "type": "success",
  "code": 200,
  "data": {
    "consignment_id": "{{consignment_id}}",
    "merchant_order_id": "{{merchant_order_id}}",
    "order_status": "Pending",
    "order_status_slug": "Pending",
    "updated_at": "2024-11-20 15:11:40",
    "invoice_id": null
  }
}
```

**Response Data**

| Field name | Field type | Optional | Description |
|---|---|---|---|
| `consignment_id` | string | No | A unique identifier for the consignment. |
| `merchant_order_id` | string | Yes | The order id you provided. |
| `order_status_slug` | string | No | Current status of your order. |

---

### 7. Get List of Cities

- **Method:** `GET`
- **Endpoint:** `/aladdin/api/v1/city-list`
- **Description:** Get the list of supported cities. *(Note: The Merchant Panel page currently displays `"Get a summary of your current stores"` under this endpoint as a documentation typo.)*

**Sample Request (cURL)**

```bash
curl --location '{{base_url}}/aladdin/api/v1/city-list' \
  --header 'Content-Type: application/json; charset=UTF-8' \
  --header 'Authorization: Bearer {{access_token}}' \
  --data ''
```

**Success Response: Status Code `200`**

```json
{
  "message": "City successfully fetched.",
  "type": "success",
  "code": 200,
  "data": {
    "data": [
      {
        "city_id": 1,
        "city_name": "Dhaka"
      },
      {
        "city_id": 2,
        "city_name": "Chittagong"
      },
      {
        "city_id": 4,
        "city_name": "Rajshahi"
      }
    ]
  }
}
```

**Response Data**

| Field name | Field type | Optional | Description |
|---|---|---|---|
| `city_id` | integer | No | A unique identifier for the city. |
| `city_name` | string | No | Formal city name. |

---

### 8. Get Zones Inside a Particular City

- **Method:** `GET`
- **Endpoint:** `/aladdin/api/v1/cities/{{city_id}}/zone-list`
- **Description:** Get List of Zones within a particular City.

**Sample Request (cURL)**

```bash
curl --location '{{base_url}}/aladdin/api/v1/cities/{{city_id}}/zone-list' \
  --header 'Content-Type: application/json; charset=UTF-8' \
  --header 'Authorization: Bearer {{access_token}}' \
  --data ''
```

**Request Parameters (Path)**

| Field name | Field type | Required | Description |
|---|---|---|---|
| `city_id` | integer | Yes | A unique identifier for the city. |

**Success Response: Status Code `200`**

```json
{
  "message": "Zone list fetched.",
  "type": "success",
  "code": 200,
  "data": {
    "data": [
      {
        "zone_id": 298,
        "zone_name": "60 feet"
      },
      {
        "zone_id": 1070,
        "zone_name": "Abdullahpur Uttara"
      },
      {
        "zone_id": 1066,
        "zone_name": "Abul Hotel "
      }
    ]
  }
}
```

**Response Data**

| Field name | Field type | Optional | Description |
|---|---|---|---|
| `zone_id` | integer | No | A unique identifier for the zone. |
| `zone_name` | string | No | Formal zone name. |

---

### 9. Get Areas Inside a Particular Zone

- **Method:** `GET`
- **Endpoint:** `/aladdin/api/v1/zones/{{zone_id}}/area-list`
- **Description:** Get List of Areas within a particular Zone.

**Sample Request (cURL)**

```bash
curl --location '{{base_url}}/aladdin/api/v1/zones/{{zone_id}}/area-list' \
  --header 'Content-Type: application/json; charset=UTF-8' \
  --header 'Authorization: Bearer {{access_token}}' \
  --data ''
```

**Request Parameters (Path)**

| Field name | Field type | Required | Description |
|---|---|---|---|
| `zone_id` | integer | Yes | A unique identifier for the zone. |

**Success Response: Status Code `200`**

```json
{
  "message": "Area list fetched.",
  "type": "success",
  "code": 200,
  "data": {
    "data": [
      {
        "area_id": 37,
        "area_name": " Bonolota",
        "home_delivery_available": true,
        "pickup_available": true
      },
      {
        "area_id": 3,
        "area_name": " Road 03",
        "home_delivery_available": true,
        "pickup_available": true
      },
      {
        "area_id": 4,
        "area_name": " Road 04",
        "home_delivery_available": true,
        "pickup_available": true
      }
    ]
  }
}
```

**Response Data**

| Field name | Field type | Optional | Description |
|---|---|---|---|
| `area_id` | integer | No | A unique identifier for the area. |
| `area_name` | string | No | Formal area name. |
| `home_delivery_available` | boolean | No | Shows if home delivery is available or not. |
| `pickup_available` | boolean | No | Shows if pickup is available or not. |

---

### 10. Price Calculation API

- **Method:** `POST`
- **Endpoint:** `/aladdin/api/v1/merchant/price-plan`
- **Description:** To calculate the price of the order, use this POST API.

**Sample Request (cURL)**

```bash
curl --location '{{base_url}}/aladdin/api/v1/merchant/price-plan' \
  --header 'Content-Type: application/json; charset=UTF-8' \
  --header 'Authorization: Bearer {{issue_token}}' \
  --data '{
   "store_id": "{{merchant_store_id}}",
   "item_type": 2,
   "delivery_type": 48,
   "item_weight": 0.5,
   "recipient_city": {{city_id}},
   "recipient_zone": {{zone_id}}
  }'
```

**Request Parameters**

| Field name | Field type | Required | Description |
|---|---|---|---|
| `store_id` | integer | Yes | `store_id` is provided by the merchant and not changeable. Sets the pickup location of the order according to the store. |
| `item_type` | integer | Yes | `1` for Document, `2` for Parcel. |
| `delivery_type` | integer | Yes | `48` for Normal Delivery, `12` for On Demand Delivery. |
| `item_weight` | float | Yes | Minimum `0.5` KG to Maximum `10` kg. Weight of your parcel in kg. |
| `recipient_city` | integer | Yes | Parcel receiver's `city_id`. |
| `recipient_zone` | integer | Yes | Parcel receiver's `zone_id`. |

**Success Response: Status Code `200`**

```json
{
  "message": "price",
  "type": "success",
  "code": 200,
  "data": {
    "price": 80,
    "discount": 0,
    "promo_discount": 0,
    "plan_id": 69,
    "cod_enabled": 1,
    "cod_percentage": 0.01,
    "additional_charge": 0,
    "final_price": 80
  }
}
```

**Response Data**

| Field name | Field type | Optional | Description |
|---|---|---|---|
| `price` | integer | No | Calculated price for given item. |
| `discount` | integer | No | Discount for the given item. |
| `promo_discount` | integer | No | Promo discount for the given item. |
| `plan_id` | integer | No | Price plan id for the given item. |
| `cod_percentage` | float | No | Cash on delivery percentage. |
| `additional_charge` | integer | No | Any additional charge for the given item. |
| `final_price` | number | No | Final price for the given item. |

---

### 11. Get Merchant Store Info

- **Method:** `GET`
- **Endpoint:** `/aladdin/api/v1/stores`
- **Description:** Get a summary of your current stores.

**Sample Request (cURL)**

```bash
curl --location '{{base_url}}/aladdin/api/v1/stores' \
  --header 'Content-Type: application/json; charset=UTF-8' \
  --header 'Authorization: Bearer {{access_token}}' \
  --data ''
```

**Success Response: Status Code `200`**

```json
{
  "message": "Store list fetched.",
  "type": "success",
  "code": 200,
  "data": {
    "data": [
      {
        "store_id": "{{merchant_store_id}}",
        "store_name": "{{merchant_store_name}}",
        "store_address": "House 123, Road 4, Sector 10, Uttara, Dhaka-1230, Bangladesh",
        "is_active": 1,
        "city_id": "{{city_id}}",
        "zone_id": "{{zone_id}}",
        "hub_id": "{{hub_id}}",
        "is_default_store": false,
        "is_default_return_store": false
      }
    ],
    "total": 1,
    "current_page": 1,
    "per_page": 1000,
    "total_in_page": 1,
    "last_page": 1,
    "path": "{{base_url}}/aladdin/api/v1/stores",
    "to": 1,
    "from": 1,
    "last_page_url": "{{base_url}}/aladdin/api/v1/stores?page=1",
    "first_page_url": "{{base_url}}/aladdin/api/v1/stores?page=1"
  }
}
```

**Response Data**

| Field name | Field type | Optional | Description |
|---|---|---|---|
| `store_id` | integer | No | A unique identifier for the store. |
| `store_name` | string | Yes | The name of the store. |
| `store_address` | string | No | Address of the store. |
| `is_active` | integer | No | `1` for active store & `0` for deactivated store. |
| `city_id` | integer | No | The city id of the store. |
| `zone_id` | integer | No | The zone id of the store. |
| `hub_id` | integer | No | The hub ID within which the store is located. |
| `is_default_store` | integer | No | `1` (or truthy) if the store is `default_store`, otherwise `0` (or `false`). |
| `is_default_return_store` | integer | No | `1` (or truthy) if the store is `default_return_store`, otherwise `0` (or `false`). |

---

## Webhook Integration

### Setup & Verification Requirements

You can integrate a webhook for status updates of individual deliveries by providing a **Callback URL** and **Webhook secret**, where you will receive a `POST` request containing event details.

During initial webhook integration verification, your endpoint must satisfy all of the following:
- Your URL should be reachable.
- Your URL should be resolved within 3 redirections.
- If using HTTPS, your SSL certificate should be valid.
- Your URL should respond within 10 seconds.
- Your URL should return status code `202` for the integration verification event.
- Your URL should return a response with header `X-Pathao-Merchant-Webhook-Integration-Secret`.
- The header `X-Pathao-Merchant-Webhook-Integration-Secret` value should be **exact**: `f3992ecc-59da-4cbe-a049-a13da2018d51`.

**Integration Verification Request Body**

```json
{
  "event": "webhook_integration"
}
```

### Webhook Configuration Form Fields

In the Merchant Panel under **Developer's API → Webhook Integration**:
- **Callback URL** (`url` input, placeholder: `https://example.com/status-update`)
- **Secret** (`text` input, placeholder: `enter your webhook secret`)
- **Events** (`Select All` checkbox + checkboxes for the 24 events below)
- **Add Webhook** button

### Webhook Headers

Headers sent by Pathao to your Callback URL on webhook deliveries:

| Header name | Header value |
|---|---|
| `X-PATHAO-Signature` | Secret provided by you during integration. |
| `Content-Type` | `application/json` |

### Event Validation Rules

Each of the 24 event sections in the dashboard includes a **TEST** tool (`Store` selector, `Merchant Order ID (Optional)` input, `TEST` button) that validates:
- Your URL should be reachable.
- Your URL should be resolved within 3 redirections.
- If using HTTPS, your SSL certificate should be valid.
- Your URL should respond within 10 seconds.
- Your URL should return a response with header `X-Pathao-Merchant-Webhook-Integration-Secret`.
- The header `X-Pathao-Merchant-Webhook-Integration-Secret` value should contain `f3992ecc-59da-4cbe-a049-a13da2018d51`.

---

### Webhook Events & Sample Payloads (All 24 Events)

| # | Event Name | `event` Slug |
|---|---|---|
| 1 | Order Created | `order.created` |
| 2 | Order Updated | `order.updated` |
| 3 | Pickup Requested | `order.pickup-requested` |
| 4 | Assigned For Pickup | `order.assigned-for-pickup` |
| 5 | Pickup | `order.picked` |
| 6 | Pickup Failed | `order.pickup-failed` |
| 7 | Pickup Cancelled | `order.pickup-cancelled` |
| 8 | At the Sorting Hub | `order.at-the-sorting-hub` |
| 9 | In Transit | `order.in-transit` |
| 10 | Received at Last Mile Hub | `order.received-at-last-mile-hub` |
| 11 | Assigned for Delivery | `order.assigned-for-delivery` |
| 12 | Delivered | `order.delivered` |
| 13 | Partial Delivery | `order.partial-delivery` |
| 14 | Return | `order.returned` |
| 15 | Delivery Failed | `order.delivery-failed` |
| 16 | On Hold | `order.on-hold` |
| 17 | Payment Invoice | `order.paid` |
| 18 | Paid Return | `order.paid-return` |
| 19 | Exchange | `order.exchanged` |
| 20 | Store Created | `store.created` |
| 21 | Store Updated | `store.updated` |
| 22 | Return Id Created | `order.return-id-created` |
| 23 | Return In Transit | `order.return-in-transit` |
| 24 | Returned To Merchant | `order.returned-to-merchant` |

#### 1. Order Created (`order.created`)
```json
{
  "consignment_id": "DL121224VS8TTJ",
  "merchant_order_id": "TS-123",
  "updated_at": "2024-12-27 23:49:43",
  "timestamp": "2024-12-27T17:49:43+00:00",
  "store_id": 130820,
  "event": "order.created",
  "delivery_fee": 83.46
}
```

#### 2. Order Updated (`order.updated`)
```json
{
  "consignment_id": "DL121224VS8TTJ",
  "merchant_order_id": "TS-123",
  "updated_at": "2024-12-27 23:50:16",
  "timestamp": "2024-12-27T17:50:16+00:00",
  "store_id": 130820,
  "event": "order.updated",
  "delivery_fee": 83.46
}
```

#### 3. Pickup Requested (`order.pickup-requested`)
```json
{
  "consignment_id": "DL121224VS8TTJ",
  "merchant_order_id": "TS-123",
  "updated_at": "2024-12-27 23:50:32",
  "timestamp": "2024-12-27T17:50:32+00:00",
  "store_id": 130820,
  "event": "order.pickup-requested",
  "delivery_fee": 83.46
}
```

#### 4. Assigned For Pickup (`order.assigned-for-pickup`)
```json
{
  "consignment_id": "DL121224VS8TTJ",
  "merchant_order_id": "TS-123",
  "updated_at": "2024-12-27 23:51:01",
  "timestamp": "2024-12-27T17:51:01+00:00",
  "store_id": 130820,
  "event": "order.assigned-for-pickup"
}
```

#### 5. Pickup (`order.picked`)
```json
{
  "consignment_id": "DL121224VS8TTJ",
  "merchant_order_id": "TS-123",
  "updated_at": "2024-12-27 23:51:17",
  "timestamp": "2024-12-27T17:51:17+00:00",
  "store_id": 130820,
  "event": "order.picked"
}
```

#### 6. Pickup Failed (`order.pickup-failed`)
```json
{
  "consignment_id": "DL121224VS8TTJ",
  "merchant_order_id": "TS-123",
  "updated_at": "2024-12-27 23:51:33",
  "timestamp": "2024-12-27T17:51:33+00:00",
  "store_id": 130820,
  "event": "order.pickup-failed"
}
```

#### 7. Pickup Cancelled (`order.pickup-cancelled`)
```json
{
  "consignment_id": "DL121224VS8TTJ",
  "merchant_order_id": "TS-123",
  "updated_at": "2024-12-27 23:51:49",
  "timestamp": "2024-12-27T17:51:49+00:00",
  "store_id": 130820,
  "event": "order.pickup-cancelled"
}
```

#### 8. At the Sorting Hub (`order.at-the-sorting-hub`)
```json
{
  "consignment_id": "DL121224VS8TTJ",
  "merchant_order_id": "TS-123",
  "updated_at": "2024-12-27 23:52:15",
  "timestamp": "2024-12-27T17:52:15+00:00",
  "store_id": 130820,
  "event": "order.at-the-sorting-hub",
  "delivery_fee": 83.46
}
```

#### 9. In Transit (`order.in-transit`)
```json
{
  "consignment_id": "DL121224VS8TTJ",
  "merchant_order_id": "TS-123",
  "updated_at": "2024-12-27 23:52:32",
  "timestamp": "2024-12-27T17:52:32+00:00",
  "store_id": 130820,
  "event": "order.in-transit"
}
```

#### 10. Received at Last Mile Hub (`order.received-at-last-mile-hub`)
```json
{
  "consignment_id": "DL121224VS8TTJ",
  "merchant_order_id": "TS-123",
  "updated_at": "2024-12-27 23:52:48",
  "timestamp": "2024-12-27T17:52:48+00:00",
  "store_id": 130820,
  "event": "order.received-at-last-mile-hub"
}
```

#### 11. Assigned for Delivery (`order.assigned-for-delivery`)
```json
{
  "consignment_id": "DL121224VS8TTJ",
  "merchant_order_id": "TS-123",
  "updated_at": "2024-12-27 23:53:05",
  "timestamp": "2024-12-27T17:53:05+00:00",
  "store_id": 130820,
  "event": "order.assigned-for-delivery"
}
```

#### 12. Delivered (`order.delivered`)
```json
{
  "consignment_id": "DL121224VS8TTJ",
  "merchant_order_id": "TS-123",
  "updated_at": "2024-12-27 23:53:23",
  "timestamp": "2024-12-27T17:53:23+00:00",
  "store_id": 130820,
  "event": "order.delivered",
  "collected_amount": 60
}
```

#### 13. Partial Delivery (`order.partial-delivery`)
```json
{
  "consignment_id": "DL121224VS8TTJ",
  "merchant_order_id": "TS-123",
  "updated_at": "2024-12-27 23:53:45",
  "timestamp": "2024-12-27T17:53:45+00:00",
  "store_id": 130820,
  "event": "order.partial-delivery",
  "collected_amount": 60,
  "reason": "This field might not be present in some cases."
}
```

#### 14. Return (`order.returned`)
```json
{
  "consignment_id": "DL121224VS8TTJ",
  "merchant_order_id": "TS-123",
  "updated_at": "2024-12-27 23:54:02",
  "timestamp": "2024-12-27T17:54:02+00:00",
  "store_id": 130820,
  "event": "order.returned",
  "reason": "This field might not be present in some cases."
}
```

#### 15. Delivery Failed (`order.delivery-failed`)
```json
{
  "consignment_id": "DL121224VS8TTJ",
  "merchant_order_id": "TS-123",
  "updated_at": "2024-12-27 23:54:21",
  "timestamp": "2024-12-27T17:54:21+00:00",
  "store_id": 130820,
  "event": "order.delivery-failed",
  "reason": "This field might not be present in some cases."
}
```

#### 16. On Hold (`order.on-hold`)
```json
{
  "consignment_id": "DL121224VS8TTJ",
  "merchant_order_id": "TS-123",
  "updated_at": "2024-12-27 23:54:46",
  "timestamp": "2024-12-27T17:54:46+00:00",
  "store_id": 130820,
  "event": "order.on-hold",
  "reason": "This field might not be present in some cases."
}
```

#### 17. Payment Invoice (`order.paid`)
```json
{
  "consignment_id": "DL121224VS8TTJ",
  "merchant_order_id": "TS-123",
  "updated_at": "2024-12-27 23:55:01",
  "timestamp": "2024-12-27T17:55:01+00:00",
  "store_id": 130820,
  "event": "order.paid",
  "invoice_id": "121224IBW19790"
}
```

#### 18. Paid Return (`order.paid-return`)
```json
{
  "consignment_id": "DL121224VS8TTJ",
  "merchant_order_id": "TS-123",
  "updated_at": "2024-12-27 23:55:17",
  "timestamp": "2024-12-27T17:55:17+00:00",
  "store_id": 130820,
  "event": "order.paid-return",
  "collected_amount": 60,
  "reason": "This field might not be present in some cases."
}
```

#### 19. Exchange (`order.exchanged`)
```json
{
  "consignment_id": "DL121224VS8TTJ",
  "merchant_order_id": "TS-123",
  "updated_at": "2024-12-27 23:55:34",
  "timestamp": "2024-12-27T17:55:34+00:00",
  "store_id": 130820,
  "event": "order.exchanged",
  "reason": "This field might not be present in some cases.",
  "collected_amount": 60
}
```

#### 20. Store Created (`store.created`)
```json
{
  "store_id": 1,
  "store_name": "Test Store",
  "store_address": "Test store address",
  "is_active": 1,
  "event": "store.created",
  "updated_at": "2024-12-27 23:55:34",
  "timestamp": "2024-12-27T17:55:34+00:00"
}
```

#### 21. Store Updated (`store.updated`)
```json
{
  "store_id": 1,
  "store_name": "Test Store",
  "store_address": "Test store address",
  "is_active": 1,
  "event": "store.updated",
  "updated_at": "2024-12-27 23:55:34",
  "timestamp": "2024-12-27T17:55:34+00:00"
}
```

#### 22. Return Id Created (`order.return-id-created`)
```json
{
  "event": "order.return-id-created",
  "consignment_id": "DL121224VS8TTJ",
  "return_consignment_id": "RL121224VS8TTJ",
  "merchant_order_id": "TS-123",
  "store_id": 130820,
  "collected_amount": 60,
  "return_type": "return|paid-return|exchange|partial-delivery",
  "reason": "This field might not be present in some cases.",
  "updated_at": "2024-12-27 23:55:34",
  "timestamp": "2024-12-27T17:55:34+00:00"
}
```

#### 23. Return In Transit (`order.return-in-transit`)
```json
{
  "event": "order.return-in-transit",
  "consignment_id": "DL121224VS8TTJ",
  "return_consignment_id": "RL121224VS8TTJ",
  "merchant_order_id": "TS-123",
  "store_id": 130820,
  "collected_amount": 60,
  "return_type": "return|paid-return|exchange|partial-delivery",
  "reason": "This field might not be present in some cases.",
  "updated_at": "2024-12-27 23:55:34",
  "timestamp": "2024-12-27T17:55:34+00:00"
}
```

#### 24. Returned To Merchant (`order.returned-to-merchant`)
```json
{
  "event": "order.returned-to-merchant",
  "consignment_id": "DL121224VS8TTJ",
  "return_consignment_id": "RL121224VS8TTJ",
  "merchant_order_id": "TS-123",
  "store_id": 130820,
  "collected_amount": 60,
  "return_type": "return|paid-return|exchange|partial-delivery",
  "reason": "This field might not be present in some cases.",
  "updated_at": "2024-12-27 23:55:34",
  "timestamp": "2024-12-27T17:55:34+00:00"
}
```

---

## Plugins and Tools

- **WordPress / WooCommerce Plugin:** https://github.com/pathao-eng/courier-woocommerce-plugin
- **Shopify Plugin:** https://apps.shopify.com/pathao-courier
