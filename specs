# Complete BullPay POS Application Flow Documentation

## **Overview**

This document provides a complete step-by-step breakdown of every operation in the BullPay POS application, from store creation through payment processing. Each step includes exact data structures, API calls, database operations, and data transformations.

## **Table of Contents**

1. [Store Creation Flow](#store-creation-flow)
2. [Webhook Processing Flow](#webhook-processing-flow)
3. [InvoiceCreated Event Processing](#invoicecreated-event-processing)
4. [InvoiceSettled Event Processing](#invoicesettled-event-processing)
5. [Database Operations](#database-operations)
6. [API Integrations](#api-integrations)
7. [Data Structures](#data-structures)

---

## **Store Creation Flow**

### **Step 1: User Submits Store Creation Form**

**Endpoint:** `POST /addStore`

**Request Body:**
```json
{
  "apiKey": "btcpay_api_key_here",
  "storeName": "My BullPay Store",
  "storeOwnerEmail": "owner@example.com",
  "defaultCurrency": "USD",
  "defaultLanguage": "en",
  "rate": "0.995",
  "bullPay": {
    "percent": 30,
    "currency": "USD",
    "token": "bull_bitcoin_api_token",
    "userId": "bull_bitcoin_user_id"
  },
  "liquidWalletDescriptor": "ct(slip77(...),elwpkh([...]xpub...))"
}
```

**Validation:**
- All fields are required
- Liquid wallet descriptor is validated via Cyphernode API

### **Step 2: BTCPay Server Store Creation**

**API Call:** `POST ${btcpayBaseUri}api/v1/stores`

**Request Headers:**
```
Authorization: token btcpay_api_key_here
Content-Type: application/json
```

**Request Body:**
```json
{
  "storeName": "My BullPay Store",
  "storeOwnerEmail": "owner@example.com",
  "defaultCurrency": "USD",
  "defaultLanguage": "en",
  "paymentTolerance": 0,
  "defaultPaymentMethod": "BTC_LightningNetwork",
  "customLogo": "https://your-logo-url.com/logo.png",
  "customCSS": "https://your-css-url.com/style.css"
}
```

**Response:**
```json
{
  "id": "store_id_from_btcpay",
  "name": "My BullPay Store",
  "website": "https://bullpay.com",
  "supportUrl": "https://bullpay.com/support"
}
```

### **Step 3: BTCPay Server User Creation**

**API Call:** `POST ${btcpayBaseUri}api/v1/users`

**Request Body:**
```json
{
  "storeOwnerEmail": "owner@example.com"
}
```

**If user exists, fetch user:**
**API Call:** `GET ${btcpayBaseUri}api/v1/users/owner@example.com`

**Response:**
```json
{
  "id": "user_id_from_btcpay",
  "email": "owner@example.com"
}
```

### **Step 4: Associate User with Store**

**API Call:** `POST ${btcpayBaseUri}api/v1/stores/{storeId}/users`

**Request Body:**
```json
{
  "userId": "user_id_from_btcpay",
  "role": "Owner"
}
```

### **Step 5: Create Webhook for Invoice Events**

**API Call:** `POST ${btcpayBaseUri}api/v1/stores/{storeId}/webhooks`

**Request Body:**
```json
{
  "storeId": "store_id_from_btcpay",
  "url": "https://your-domain.com/forward",
  "secret": "webhook_secret_from_env",
  "authorizedEvents": {
    "everything": false,
    "specificEvents": [
      "InvoiceCreated",
      "InvoiceSettled"
    ]
  }
}
```

**Response:**
```json
{
  "id": "webhook_id",
  "url": "https://your-domain.com/forward",
  "authorizedEvents": {
    "everything": false,
    "specificEvents": ["InvoiceCreated", "InvoiceSettled"]
  }
}
```

### **Step 6: Create Lightning Payment Method**

**API Call:** `POST ${btcpayBaseUri}api/v1/stores/{storeId}/payment-methods`

**Request Body:**
```json
{
  "storeId": "store_id_from_btcpay",
  "cryptoCode": "BTC",
  "connectionString": "Internal Node",
  "enabled": true
}
```

### **Step 7: Store in Local Database**

**SQL Operation:**
```sql
INSERT INTO stores (storeId, rate, bullPay, liquidWalletDescriptor) 
VALUES (?, ?, ?, ?)
```

**Parameters:**
- `storeId`: "store_id_from_btcpay"
- `rate`: "0.995"
- `bullPay`: JSON string of BullPay config
- `liquidWalletDescriptor`: "ct(slip77(...),elwpkh([...]xpub...))"

### **Step 8: Return Success Response**

**Response:**
```json
{
  "success": true,
  "error": false,
  "btcPayServerAppId": "store_id_from_btcpay",
  "storeType": "bullpay-liquid",
  "paymentMethods": ["Lightning Network (receiving)"],
  "bullPayConfig": {
    "percent": 30,
    "currency": "USD",
    "userId": "bull_bitcoin_user_id"
  }
}
```

---

## **Webhook Processing Flow**

### **Step 1: Webhook Receipt**

**Endpoint:** `POST /forward`

**Headers:**
```
btcpay-sig: sha256=hmac_signature
Content-Type: application/json
```

**Request Body (InvoiceCreated):**
```json
{
  "storeId": "store_id_from_btcpay",
  "invoiceId": "invoice_id_from_btcpay",
  "status": "InvoiceCreated",
  "metadata": {
    "buyerEmail": "customer@example.com",
    "orderId": "optional_order_id"
  }
}
```

**Request Body (InvoiceSettled):**
```json
{
  "storeId": "store_id_from_btcpay",
  "invoiceId": "invoice_id_from_btcpay",
  "status": "InvoiceSettled",
  "metadata": {
    "buyerEmail": "customer@example.com"
  }
}
```

### **Step 2: HMAC Verification**

**Process:**
1. Extract signature from `btcpay-sig` header
2. Create HMAC SHA256 hash of request body using `WEBHOOK_SECRET`
3. Compare `sha256=${hash}` with signature
4. If mismatch, return 401 Unauthorized

### **Step 3: Store Lookup**

**SQL Operation:**
```sql
SELECT * FROM stores WHERE storeId = ?
```

**Parameters:**
- `storeId`: "store_id_from_btcpay"

**Result:**
```json
{
  "id": 1,
  "storeId": "store_id_from_btcpay",
  "rate": "0.995",
  "bullPay": "{\"percent\":30,\"currency\":\"USD\",\"token\":\"bull_bitcoin_api_token\",\"userId\":\"bull_bitcoin_user_id\"}",
  "liquidWalletDescriptor": "ct(slip77(...),elwpkh([...]xpub...))",
  "appId": "app_id_from_btcpay"
}
```

---

## **InvoiceCreated Event Processing**

### **Step 1: Fetch Invoice Details**

**API Call:** `GET ${btcpayBaseUri}api/v1/stores/{storeId}/invoices/{invoiceId}`

**Response:**
```json
{
  "id": "invoice_id_from_btcpay",
  "storeId": "store_id_from_btcpay",
  "amount": "1000000",
  "currency": "BTC",
  "status": "new",
  "metadata": {
    "buyerEmail": "customer@example.com"
  }
}
```

### **Step 2: Calculate Bitcoin Amounts**

**Process:**
1. Convert satoshis to BTC: `btcTotal = 1000000 / 100000000 = 0.01 BTC`
2. Calculate fiat conversion amount: `fiatConversionBtcAmount = 0.01 * (30 / 100) = 0.003 BTC`
3. Calculate liquid amount: `liquidBtcAmount = 0.01 - 0.003 = 0.007 BTC`

### **Step 3: Create BullPay Order**

**API Call:** `POST https://api05.bullbitcoin.dev/ak/api-orders`

**Request Headers:**
```
X-API-Key: bull_bitcoin_api_token
Content-Type: application/json
```

**Request Body:**
```json
{
  "jsonrpc": "2.0",
  "id": "1",
  "method": "createBullPaySellOrder",
  "params": {
    "fiatCurrency": "USD",
    "bitcoinAmount": 0.003,
    "btcpayInvoiceId": "invoice_id_from_btcpay"
  }
}
```

**Response:**
```json
{
  "result": {
    "orderId": "bull_pay_order_id",
    "bolt11Invoice": "lntb1q...",
    "status": "pending"
  }
}
```

### **Step 4: Store Order Details**

**SQL Operation:**
```sql
UPDATE invoices SET bullPayOrderId = ? WHERE storeId = ? AND invoiceId = ?
```

**Parameters:**
- `bullPayOrderId`: "bull_pay_order_id"
- `storeId`: "store_id_from_btcpay"
- `invoiceId`: "invoice_id_from_btcpay"

**SQL Operation:**
```sql
UPDATE invoices SET bullPayBolt11Invoice = ? WHERE storeId = ? AND invoiceId = ?
```

**Parameters:**
- `bullPayBolt11Invoice`: "lntb1q..."
- `storeId`: "store_id_from_btcpay"
- `invoiceId`: "invoice_id_from_btcpay"

### **Step 5: Update BTCPay Invoice Metadata**

**API Call:** `PUT ${btcpayBaseUri}api/v1/stores/{storeId}/invoices/{invoiceId}`

**Request Body:**
```json
{
  "metadata": {
    "bullPayOrderId": "bull_pay_order_id",
    "bullPayBolt11Invoice": "lntb1q...",
    "bullPayStatus": "created",
    "bullPayCreatedAt": "2024-01-15T10:30:00.000Z",
    "bullPayFiatConversionAmount": 0.003
  }
}
```

---

## **InvoiceSettled Event Processing**

### **Step 1: Retrieve Bolt11 Invoice**

**SQL Operation:**
```sql
SELECT bullPayBolt11Invoice FROM invoices WHERE storeId = ? AND invoiceId = ?
```

**Parameters:**
- `storeId`: "store_id_from_btcpay"
- `invoiceId`: "invoice_id_from_btcpay"

**Result:**
```json
{
  "bullPayBolt11Invoice": "lntb1q..."
}
```

### **Step 2: Pay Bolt11 Invoice via BTCPay Lightning Node**

**API Call:** `POST ${btcpayBaseUri}api/v1/lightning/btc/pay`

**Request Headers:**
```
Authorization: token btcpay_api_key_here
Content-Type: application/json
```

**Request Body:**
```json
{
  "bolt11": "lntb1q..."
}
```

**Response:**
```json
{
  "paymentHash": "payment_hash_here",
  "status": "accepted"
}
```

### **Step 3: Calculate Liquid Payment Amount**

**Process:**
1. Fetch invoice details again
2. Calculate total BTC: `btcTotal = 1000000 / 100000000 = 0.01 BTC`
3. Calculate fiat conversion: `fiatConversionBtcAmount = 0.01 * (30 / 100) = 0.003 BTC`
4. Calculate liquid amount: `liquidBtcAmount = 0.01 - 0.003 = 0.007 BTC`

### **Step 4: Send Payment to Liquid Network**

**API Call:** `POST ${cyphernodeBaseUrl}/liquidPayment`

**Request Headers:**
```
Authorization: Bearer jwt_token_here
Content-Type: application/json
```

**Request Body:**
```json
{
  "amount": 0.007,
  "descriptor": "ct(slip77(...),elwpkh([...]xpub...))"
}
```

**Response:**
```json
{
  "success": true,
  "hash": "liquid_transaction_hash",
  "address": "liquid_address",
  "status": "confirmed"
}
```

### **Step 5: Get BullPay Order Summary**

**API Call:** `POST https://api05.bullbitcoin.dev/ak/api-orders`

**Request Headers:**
```
X-API-Key: bull_bitcoin_api_token
Content-Type: application/json
```

**Request Body:**
```json
{
  "jsonrpc": "2.0",
  "id": "1",
  "method": "getBullPayOrderSummary",
  "params": {
    "orderId": "bull_pay_order_id"
  }
}
```

**Response:**
```json
{
  "result": {
    "orderId": "bull_pay_order_id",
    "status": "completed",
    "fiatAmount": 120.50,
    "bitcoinAmount": 0.003,
    "currency": "USD"
  }
}
```

### **Step 6: Update BTCPay Invoice Metadata with Final Details**

**API Call:** `PUT ${btcpayBaseUri}api/v1/stores/{storeId}/invoices/{invoiceId}`

**Request Body:**
```json
{
  "metadata": {
    "bullPayStatus": "completed",
    "bullPayCompletedAt": "2024-01-15T10:35:00.000Z",
    "bullPayOrderSummary": {
      "orderId": "bull_pay_order_id",
      "status": "completed",
      "fiatAmount": 120.50,
      "bitcoinAmount": 0.003,
      "currency": "USD"
    },
    "liquidTransaction": {
      "hash": "liquid_transaction_hash",
      "address": "liquid_address",
      "status": "confirmed",
      "amount": 0.007
    },
    "liquidTransactionProcessedAt": "2024-01-15T10:35:00.000Z"
  }
}
```

### **Step 7: Record Payment in Database**

**SQL Operation:**
```sql
INSERT INTO payments (paymentId, storeId, invoiceId, timestamp, feeRetained, liquidTxHash, bullPayOrderId) 
VALUES (?, ?, ?, ?, ?, ?, ?)
```

**Parameters:**
- `paymentId`: "random_16_byte_hex"
- `storeId`: "store_id_from_btcpay"
- `invoiceId`: "invoice_id_from_btcpay"
- `timestamp`: 1705312500 (Unix timestamp)
- `feeRetained`: null
- `liquidTxHash`: "liquid_transaction_hash"
- `bullPayOrderId`: "bull_pay_order_id"

### **Step 8: Send Email Notification**

**API Call:** SendGrid API

**Email Content:**
```json
{
  "to": "customer@example.com",
  "from": "noreply@bullpay.com",
  "subject": "Payment Processing Complete - BullPay",
  "html": "<h2>Payment Processing Complete</h2><p>Your payment has been successfully processed through BullPay.</p><h3>Transaction Details:</h3><ul><li><strong>Invoice Description:</strong> Payment</li><li><strong>Bitcoin Amount:</strong> 0.01 BTC</li><li><strong>Fiat Conversion:</strong> 0.003 BTC → USD</li><li><strong>Liquid Transaction ID:</strong> liquid_transaction_hash</li><li><strong>Bull Bitcoin Order ID:</strong> bull_pay_order_id</li><li><strong>Processing Time:</strong> 1/15/2024, 10:35:00 AM</li></ul><p><strong>Summary:</strong> 30% of your payment was converted to USD, and the remainder (0.007 BTC) was sent to the Liquid Network.</p><p>Thank you for using BullPay!</p>"
}
```

---

## **Database Operations**

### **Stores Table**

**Schema:**
```sql
CREATE TABLE stores (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    storeId TEXT NOT NULL,
    rate TEXT NOT NULL,
    bullPay TEXT NOT NULL,
    liquidWalletDescriptor TEXT NOT NULL,
    appId TEXT DEFAULT NULL,
    CONSTRAINT check_bullpay_required 
    CHECK (bullPay IS NOT NULL AND liquidWalletDescriptor IS NOT NULL)
);
```

**Sample Data:**
```json
{
  "id": 1,
  "storeId": "store_id_from_btcpay",
  "rate": "0.995",
  "bullPay": "{\"percent\":30,\"currency\":\"USD\",\"token\":\"bull_bitcoin_api_token\",\"userId\":\"bull_bitcoin_user_id\"}",
  "liquidWalletDescriptor": "ct(slip77(...),elwpkh([...]xpub...))",
  "appId": "app_id_from_btcpay"
}
```

### **Invoices Table**

**Schema:**
```sql
CREATE TABLE invoices (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    storeId TEXT NOT NULL,
    invoiceId TEXT NOT NULL,
    bullPayOrderId TEXT,
    bullPayBolt11Invoice TEXT,
    isProcessing BOOLEAN DEFAULT FALSE,
    isProcessed BOOLEAN DEFAULT FALSE
);
```

**Sample Data:**
```json
{
  "id": 1,
  "storeId": "store_id_from_btcpay",
  "invoiceId": "invoice_id_from_btcpay",
  "bullPayOrderId": "bull_pay_order_id",
  "bullPayBolt11Invoice": "lntb1q...",
  "isProcessing": false,
  "isProcessed": true
}
```

### **Payments Table**

**Schema:**
```sql
CREATE TABLE payments (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    paymentId TEXT NOT NULL,
    storeId TEXT NOT NULL,
    invoiceId TEXT NOT NULL,
    timestamp INT NOT NULL,
    feeRetained TEXT,
    liquidTxHash TEXT,
    bullPayOrderId TEXT
);
```

**Sample Data:**
```json
{
  "id": 1,
  "paymentId": "random_16_byte_hex",
  "storeId": "store_id_from_btcpay",
  "invoiceId": "invoice_id_from_btcpay",
  "timestamp": 1705312500,
  "feeRetained": null,
  "liquidTxHash": "liquid_transaction_hash",
  "bullPayOrderId": "bull_pay_order_id"
}
```

---

## **API Integrations**

### **BTCPay Server API**

**Base URL:** `https://your-btcpay-instance.com/`

**Authentication:** `Authorization: token {api_key}`

**Endpoints Used:**
- `POST /api/v1/stores` - Create store
- `POST /api/v1/users` - Create user
- `GET /api/v1/users/{email}` - Get user
- `POST /api/v1/stores/{storeId}/users` - Associate user with store
- `POST /api/v1/stores/{storeId}/webhooks` - Create webhook
- `POST /api/v1/stores/{storeId}/payment-methods` - Create payment method
- `GET /api/v1/stores/{storeId}/invoices/{invoiceId}` - Get invoice
- `PUT /api/v1/stores/{storeId}/invoices/{invoiceId}` - Update invoice metadata
- `POST /api/v1/lightning/btc/pay` - Pay bolt11 invoice

### **Bull Bitcoin API**

**Base URL:** `https://api05.bullbitcoin.dev/ak`

**Authentication:** `X-API-Key: {api_token}`

**Endpoints Used:**
- `POST /api-orders` - Create BullPay order
- `POST /api-orders` - Get BullPay order summary

### **Cyphernode API**

**Base URL:** `https://your-cyphernode-instance.com`

**Authentication:** JWT Bearer token

**Endpoints Used:**
- `POST /validateLiquidDescriptor` - Validate Liquid descriptor
- `POST /liquidPayment` - Send Liquid payment

### **SendGrid API**

**Authentication:** API key in headers

**Endpoint Used:**
- `POST /v3/mail/send` - Send email notification

---

## **Data Structures**

### **BullPay Configuration**
```typescript
interface BullPayConfig {
  percent: number;        // Percentage for fiat conversion (e.g., 30)
  currency: string;       // Fiat currency (e.g., "USD", "CAD", "EUR")
  token: string;          // Bull Bitcoin API token
  userId: string;         // Bull Bitcoin user ID
}
```

### **BTCPay Webhook**
```typescript
interface BTCPayWebhook {
  storeId: string;
  invoiceId: string;
  status: 'new' | 'paid' | 'confirmed' | 'complete' | 'expired' | 'invalid';
  metadata?: {
    buyerEmail?: string;
    orderId?: string;
    [key: string]: any;
  };
  [key: string]: any;
}
```

### **BTCPay Invoice**
```typescript
interface BTCPayInvoice {
  id: string;
  storeId: string;
  amount: string;         // Amount in satoshis
  currency: string;       // Usually "BTC"
  status: string;
  metadata?: Record<string, any>;
  [key: string]: any;
}
```

### **BullPay Order Response**
```typescript
interface BullPayOrderResponse {
  orderId: string;
  bolt11Invoice: string;
  status: string;
  [key: string]: any;
}
```

### **BullPay Order Summary**
```typescript
interface BullPayOrderSummary {
  orderId: string;
  status: string;
  fiatAmount: number;
  btcAmount: number;
  currency: string;
  [key: string]: any;
}
```

### **Liquid Payment Result**
```typescript
interface LiquidPaymentResult {
  success: boolean;
  hash?: string;
  address?: string;
  status?: string;
  error?: string;
}
```

### **Bolt11 Payment Result**
```typescript
interface Bolt11PaymentResult {
  success: boolean;
  hash?: string;
  status?: string;
  error?: string;
}
```

---

## **Error Handling**

### **Common Error Scenarios**

1. **Store Not Found**
   - **Trigger:** Webhook received for unknown store
   - **Response:** 404 "Store not found"

2. **Invalid Liquid Descriptor**
   - **Trigger:** Store creation with invalid descriptor
   - **Response:** 400 "Invalid Liquid wallet descriptor"

3. **BullPay API Error**
   - **Trigger:** Failed order creation or summary retrieval
   - **Response:** 500 with error details

4. **BTCPay API Error**
   - **Trigger:** Failed store/user creation or invoice operations
   - **Response:** 400/500 with error details

5. **Cyphernode API Error**
   - **Trigger:** Failed Liquid payment or descriptor validation
   - **Response:** 500 with error details

6. **Bolt11 Payment Error**
   - **Trigger:** Failed Lightning payment
   - **Response:** 500 "Bolt11 payment failed"

7. **Database Error**
   - **Trigger:** Failed database operations
   - **Response:** 500 "Internal server error"

---

## **Security Considerations**

### **HMAC Verification**
- All webhook requests must include valid HMAC signature
- Signature created using `WEBHOOK_SECRET` environment variable
- Invalid signatures return 401 Unauthorized

### **API Key Protection**
- BTCPay API key used for all BTCPay operations
- Bull Bitcoin API token used for BullPay operations
- Cyphernode API credentials used for Liquid operations

### **Data Validation**
- All input data validated before processing
- Liquid descriptors validated via Cyphernode API
- Required fields checked before database operations

---

## **Environment Variables**

### **Required Variables**
```bash
WEBHOOK_SECRET=your_webhook_secret_here
BTCPAY_BASE_URI=https://your-btcpay-instance.com/
BTCPAY_API_KEY=your_btcpay_api_key_here
INTERNAL_KEY=your_internal_api_key_here
```

### **Optional Variables**
```bash
PORT=3000
DB_LOCATION=./data/bullpay.db
BASE_PATH=/path/to/bullpay
DEFAULT_LOGO_URI=https://your-logo-url.com/logo.png
DEFAULT_CSS_URI=https://your-css-url.com/style.css
SENDGRID_API_KEY=your_sendgrid_api_key
CYPHERNODE_BASE_URL=https://your-cyphernode-instance.com
CYPHERNODE_API_ID=your_cyphernode_api_id
CYPHERNODE_API_KEY=your_cyphernode_api_key
TWILIO_ACCOUNT_SID=your_twilio_sid
TWILIO_AUTH_TOKEN=your_twilio_token
TWILIO_PHONE_NUMBER=+1234567890
```

---

This documentation provides a complete understanding of every operation in the BullPay POS application, including exact data structures, API calls, database operations, and error handling scenarios.
