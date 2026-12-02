This folder describes how the connector works: its modules (this file), the architecture of the Composable Commerce
mode ([Architecture.pdf](Architecture.pdf)), a [Postman collection](paypal.postman_collection.json) with its
documentation ([PayPal.md](PayPal.md)) and [example workflows](workflows/README.md) for legacy mode.
Installation and configuration: [README](../README.md). The configuration values of each module are declared in
[connect.yaml](../connect.yaml).

The connector consists of 5 main modules. `common-connect` is not a directly installable module, it contains the code
used by other modules.

# Composable Commerce mode

This mode uses the following three modules. [Architecture.pdf](Architecture.pdf) shows its architecture.

## paypal-commercetools-extension

**Triggered by:** a commercetools [API Extension](https://docs.commercetools.com/api/projects/api-extensions)
(endpoint `/paypal-commercetools-extension`) on every update of a payment of the type `paypal-payment-type` or a
customer of the type `paypal-customer-type`, and PayPal webhooks (endpoint `/paypal-webhooks`).

**What it does:**

- updates to the fields `createOrderRequest`, `captureOrderRequest`, etc. are handled by calling the corresponding
  PayPal endpoint and returning the response in the corresponding custom fields (e.g. `createOrderResponse`)
- it should be called by the merchant's backend
- request examples: [Postman collection](paypal.postman_collection.json), documented in [PayPal.md](PayPal.md)
- PayPal webhooks: answers with status 200 and, depending on the webhook message type, updates payments, transactions
  and/or customers in commercetools

## paypal-commercetools-events

**Triggered by:** commercetools events.

**What it does:**

- when a parcel is created for an order which was paid with a PayPal integrated payment, the tracking information is
  sent to PayPal (you can deactivate that feature by disabling the `sendTrackingToPayPal` flag in the custom object
  (key: `settings`, container: `paypal-commercetools-connector`) or in the custom application)

## paypal-commercetools-custom-application

**Triggered by:** the merchant, through a new entry in the Merchant Center menu.

**What it does:**

- adjusts certain settings for PayPal, including
  - accepted payment methods
  - whether the intent should be capture or authorize
  - where to include the checkout buttons
  - the styling of the buttons
  - 3D secure settings
  - PayLater Messaging
  - RatePay
- in Checkout mode only a limited set of settings is supported, and the Checkout application and `processor`
  environment settings take priority over the custom application. Please open an issue if you are interested in any
  settings support not included yet.

**Setup:** create a custom application in the commercetools Merchant Center with the following settings:

- name: PayPal - Partner Payment Panel
- URI-Path: paypal-payment-panel

When deploying the connect app, provide the Custom Application ID that is provided when you added the Custom
Application in the Merchant Center.

# Checkout mode

This mode uses all five modules: the three above and the following two.

## processor

**Triggered by:** the enabler from the buyer's browser, and the
[Payment Intents API](https://docs.commercetools.com/checkout/payment-intents-api) through the commercetools Checkout
host. Nothing else is meant to call it.

**What it does:**

- backend-for-frontend for `enabler`, which merchants previously had to build themselves
- details: [processor/README.md](../processor/README.md) for local development, required API scopes, endpoints and
  authentication

## enabler

**Triggered by:** commercetools Checkout, which loads it in the buyer's browser.

**What it does:**

- frontend payment components for commercetools Checkout
- built from the former [npm client](https://www.npmjs.com/package/paypal-commercetools-client) and the
  [workflows integration example](workflows/README.md), which are no longer supported
- merchants not using commercetools Checkout can still host the components themselves (legacy mode), with limited
  backward compatibility with the npm client
- details: [enabler/README.md](../enabler/README.md) for the differences between legacy mode and Checkout mode and for
  [local development](../enabler/README.md#local-development)
