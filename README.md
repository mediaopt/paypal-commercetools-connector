![build](https://github.com/mediaopt/paypal-commercetools-connector/actions/workflows/build.yml/badge.svg)
![test](https://github.com/mediaopt/paypal-commercetools-connector/actions/workflows/test.yml/badge.svg)
![audit](https://github.com/mediaopt/paypal-commercetools-connector/actions/workflows/audit.yml/badge.svg)

<p style="text-align: center">
  <a href="https://commercetools.com/">
    <img alt="commercetools logo" src="https://unpkg.com/@commercetools-frontend/assets/logos/commercetools_primary-logo_horizontal_RGB.png">
  </a><br/>
    <a href="https://www.paypal.com/de/business/accept-payments">
    <img alt="PayPal logo" src="https://www.paypalobjects.com/webstatic/de_DE/i/de-pp-logo-200px.png">
  </a><br>
</p>

PayPal Complete Payments by PayPal for Composable Commerce and Checkout is a Checkout compatible [connect application](https://docs.commercetools.com/connect) to integrate PayPal payment methods and package tracking into commercetools. It follows the folder structure to ensure certification & deployment from commercetools connect team as stated [here](https://github.com/commercetools/connect-application-kit#readme).

It is listed among the [commercetools technology partners](https://commercetools.com/technology-partners/paypal).

The payments demo can be seen at https://braintree-paypal-demo.mediao.pt/paypal/.

## Latest release notes

Refer to the GitHub repository [release notes](https://github.com/mediaopt/paypal-commercetools-connector/releases) for the comprehensive list of connector releases and changelogs. The latest release tag is the same as the version of the connector available in the commercetools Merchant Center.

## Release notification

If you would like to be notified whenever a new certified version is released, please subscribe to the release event in this repository by clicking `Watch` -> `Custom` -> `Releases` -> `Apply`.

## For Existing Users

**ALL EXISTING FUNCTIONALITY OF EXTENSION, EVENTS AND CUSTOM APPLICATION MODULES IS PRESERVED UPON UPGRADE TO commercetools CHECKOUT COMPATIBLE EDITION.**

The custom application works as before in the Composable Commerce mode, but supports only a limited set of settings in the Checkout mode (see [docs](docs/README.md#paypal-commercetools-custom-application)).

### Using the connector without the Checkout mode

See [Using the connector without Checkout mode](#using-the-connector-without-checkout-mode).

### Using the [PayPal npm client](https://www.npmjs.com/package/paypal-commercetools-client)

The client is discontinued. Its components are transferred to the `enabler` module of the Checkout compatible connector edition, with **limited backward compatibility**: merchants not using commercetools Checkout can still host these components themselves (called _legacy mode_ in this documentation), or use the [PayPal JS SDK](https://developer.paypal.com/sdk/js/) directly.

Due to commercetools Checkout limitations, the following features are currently supported in legacy mode only:

- vaulting a payment method without a payment ("pure vault")
- storing PayPal and Venmo payment methods for future use (storing credit cards is fully supported in Checkout mode as well)
- [multiple shipping mode](#limited-support-multiple-shipping-mode), which has limited support in general

If you want to use these features in commercetools Checkout, please open an issue.

See [enabler/README.md](enabler/README.md) for how legacy mode differs from Checkout mode.

#### Migrating to the Checkout compatible connector

The `processor` module now provides the backend-for-frontend that was previously the merchant's responsibility, so the separate endpoint URLs of the npm client components are replaced with one link to the installed processor application. Please see [Checkout mode installation and configuration](#checkout-mode-installation-and-configuration) and the [demo website](https://braintree-paypal-demo.mediao.pt/paypal/) for implementation details.

## Modes

- **Composable Commerce mode** (`paypal-commercetools-extension`, `paypal-commercetools-events`, `paypal-commercetools-custom-application`):
  your backend triggers PayPal calls by updating commercetools payments and customers, handled by an
  [API Extension](https://docs.commercetools.com/api/projects/api-extensions); payment settings and the design of the
  frontend components are controlled from the Merchant Center.
- **Checkout mode** (all five modules, adding `processor` and `enabler`): the payment components run in
  [commercetools Checkout](https://docs.commercetools.com/checkout/overview), and payments are managed afterwards through
  the [Payment Intents API](https://docs.commercetools.com/checkout/payment-intents-api).

The modes are compatible with each other and intended to be shipped together. Checkout payments can be fine-tuned via the extension module beyond what Checkout itself permits, are updated by the events module when a relevant action happens on the PayPal side, and the Checkout components' design can be adjusted in the custom application.

How each module works: [docs](docs).

## Prerequisites

To use the connector you need to have the following:

- commercetools Composable Commerce account and [API client](https://docs.commercetools.com/api/projects/api-clients#apiclient) credentials, namely:

| credential    | environmental variable | description                                           |
| ------------- | ---------------------- | ----------------------------------------------------- |
| region        | CTP_REGION             | region, in which your commercetools project is hosted |
| project key   | CTP_PROJECT_KEY        | the key of your commercetools project                 |
| client ID     | CTP_CLIENT_ID          | the ID of your commercetools API client               |
| client secret | CTP_CLIENT_SECRET      | the secret of your commercetools API client           |
| scope         | CTP_SCOPE              | the scope of your commercetools API client; for Checkout, see [Required scopes](https://docs.commercetools.com/learning-implement-checkout/implement-commercetools-checkout/set-up-checkout#required-scopes) |

- [PayPal business customer account](https://www.paypal.com/de/business/getting-started) and [API client](https://developer.paypal.com/api/rest/#link-getclientidandclientsecret) credentials,namely:

| credential    | environmental variable | description                                                       |
| ------------- | ---------------------- | ----------------------------------------------------------------- |
| client ID     | PAYPAL_CLIENT_ID       | the ID of your PayPal API client                                  |
| client secret | PAYPAL_CLIENT_SECRET   | the secret of your PayPal API client                              |
| environment   | PAYPAL_ENVIRONMENT     | the environment of your PayPal API client (production or sandbox) |

Optionally for sending PayPal Pay Upon Invoice custom emails please provide SMTP credentials:

- SMTP_HOST
- SMTP_PORT
- SMTP_USERNAME
- SMTP_SENDER
- SMTP_PASSWORD

Additionally for Checkout mode (`processor`), see [connect.yaml](connect.yaml) for the full list:

| environmental variable | required | description                                                                                                 |
| ---------------------- | -------- | ----------------------------------------------------------------------------------------------------------- |
| CTP_AUTH_URL           | yes      | commercetools Auth URL, e.g. `https://auth.europe-west1.gcp.commercetools.com`                              |
| CTP_API_URL            | yes      | commercetools API URL, e.g. `https://api.europe-west1.gcp.commercetools.com`                                |
| CTP_SESSION_URL        | yes      | commercetools Session API URL, e.g. `https://session.europe-west1.gcp.commercetools.com`                    |
| CTP_CHECKOUT_URL       | yes      | commercetools Checkout API URL, e.g. `https://checkout.europe-west1.gcp.commercetools.com`                  |
| CTP_JWKS_URL           | yes      | JWKs URL for JWT validation, e.g. `https://mc-api.europe-west1.gcp.commercetools.com/.well-known/jwks.json` |
| CTP_JWT_ISSUER         | yes      | JWT issuer for JWT validation, e.g. `https://mc-api.europe-west1.gcp.commercetools.com`                     |

See [processor/.env.template](processor/.env.template) for the format and defaults of the JSON variables and for the optional variables.

The commercetools API client used by `processor` needs at least the following scopes (the processor health check fails otherwise): `manage_payments`, `view_sessions`, `view_api_clients`, `manage_orders`, `introspect_oauth_tokens`, `manage_checkout_payment_intents`, `manage_types`, plus `manage_payment_methods` if [stored payment methods](#stored-payment-methods) are enabled.

If you already use custom types for commercetools payment, customer or payment_interaction please consider using the corresponding types keys for PAYMENT_TYPE_KEY, CUSTOMER_TYPE_KEY and PAYMENT_INTERACTION_TYPE_KEY. Please see the corresponding [commercetools tutorial](https://docs.commercetools.com/tutorials/composable-custom-types) for details.

## Instructions

### Merchant Center application

This step is required if the connector is deployed through the commercetools Merchant Center or through the commercetools Connect API.

- create a [custom application draft](https://docs.commercetools.com/merchant-center/managing-custom-applications#add-a-custom-application). The connector app later will be hosted by commercetools, so no valid application url is actually needed.
- use the entry point URI path that you selected and custom application id (available after registering the app) to deploy the connector.
- after the connector is deployed, the application can be accessed in the custom applications installations.

### Deployment through commercetools

The connector can be installed [directly from the Merchant Center](https://docs.commercetools.com/merchant-center/connect) or deployed from the GitHub repository via [commercetools Connect API](https://docs.commercetools.com/connect/).

### Local running

#### Composable Commerce mode

To run the connector locally for test purposes:

- `cd paypal-commercetools-extension` or `cd paypal-commercetools-events`
- run `npm install` to install the dependencies
- insert commercetools and PayPal credentials to `.env` file
- for paypal-commercetools-extension run `./bin/ngrok.sh` to start ngrok and insert the dynamic url in the `.env` file as specified in post-deploy script
- for paypal-commercetools-extension run `npm run connector:post-deploy` to register the extension with the public ngrok url
- run `npm run start:dev` to build the application

#### Checkout mode

- in both `processor` and `enabler` run `cp .env.template .env` and fill in the values
- build the shared module: `cd common-connect`, `npm install`, `npm run build`
- from the repository root run `docker compose up` to start:
  - the local JWT mock server (`http://localhost:9002`)
  - the processor (`http://localhost:8080`)
  - the enabler development page (`http://localhost:3000`)
- open `http://localhost:3000`, enter a cart id and the page creates a commercetools session and mounts the payment components

`docker-compose.yaml` overrides `CTP_JWKS_URL`, `CTP_JWT_ISSUER` (`https://issuer.com`) and `VITE_PROCESSOR_URL`, so their `.env` values are not used locally. See [processor/README.md](processor/README.md) for authentication details, including how to get a local JWT.

In production the [Payment Intents API](https://docs.commercetools.com/checkout/payment-intents-api) is called on commercetools' own Checkout host, which forwards to the processor's `POST /operations/payment-intents/:id` route. Locally there's no Checkout host in front of the processor, so that route can be called directly for testing. Note that on stage/production a commercetools order is required to reach the Payment Intents API.

### Hosting externally

Please set your application url (see the example in [ngrok.sh](./paypal-commercetools-extension/bin/ngrok.sh)) in the `.env` file and run post-deploy script. The url should be accessible externally.

### Using the connector without Checkout mode

If you deploy the connector yourself (via the commercetools Connect API or other services), you can remove `processor` and `enabler` from `connect.yaml` and the repository to speed up the installation. `common-connect` must remain, as the extension module depends on it. If you use a package manager other than npm (e.g. yarn), replace the `"common-connect": "file:../common-connect"` dependency in `paypal-commercetools-extension` (and `processor`, if kept) with your package manager's equivalent (for yarn: `"common-connect": "link:../common-connect"`).

### Checkout mode installation and configuration

The `processor` is designed to be driven by the `enabler` only. The one part of its API meant to be triggered by the merchant is the [Payment Intents API](https://docs.commercetools.com/checkout/payment-intents-api) (`capturePayment`, `cancelPayment`, `refundPayment`), called on commercetools' own Checkout host (`checkout.<region>.commercetools.com/{projectKey}/payment-intents/{paymentId}`) — never on the processor directly. See [enabler/README.md](enabler/README.md#paypal-express-legal-review-requirement-paypal_redirect_on_approve) for how capture works after a PayPal Express review redirect.

To use the commercetools Checkout compatible track (`processor`/`enabler`), create a Checkout application in the [Merchant Center](https://docs.commercetools.com/checkout/overview#merchant-center-configuration). In the application payment integrations you can select this connector and configure the payment methods available. **Apart from Pay Upon Invoice and Venmo, the connector does not restrict which payment methods are offered to a buyer by country or currency — this is your responsibility to configure**, via a payment integration predicate, in the Merchant Center → Checkout application → payment integration screen.

#### Payment methods and their restrictions

| Category | Method                                   | Checkout reference  | Recommended predicate                                                                                                                                                                                                                 |
| -------- | ---------------------------------------- | ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Standard | PayPal                                   | `paypal`            | None needed                                                                                                                                                                                                                           |
| Standard | Credit Card (`CardFields`)               | `card`              | None needed                                                                                                                                                                                                                           |
| Standard | SEPA (`Sepa`)                            | *Sepa*¹             | must be determined based on PayPal merchant settings                                                                                                                                                                                  |
| Standard | Pay Later (`PayLater`)                   | *PayLater*¹         | `billingAddress.country = "AU" or billingAddress.country = "US" or billingAddress.country = "FR" or billingAddress.country = "DE" or billingAddress.country = "IT" or billingAddress.country = "ES" or billingAddress.country = "GB"` |
| Standard | Credit Card button (`PayPalCreditCard`)² | *PayPalCreditCard*¹ | None needed                                                                                                                                                                                                                           |
| Standard | All funding sources (`AllButtons`)       | *AllButtons*¹       | None needed                                                                                                                                                                                                                           |
| Standard | Venmo                                    | *Venmo*¹            | `billingAddress.country = "US" and totalPrice.currencyCode = "USD"`                                                                                                                                                                   |
| Standard | Apple Pay (`ApplePay`)                   | `applepay`          | None needed                                                                                                                                                                                                                           |
| Standard | Google Pay (`GooglePay`)                 | `googlepay`         | None needed                                                                                                                                                                                                                           |
| Express  | PayPal Buy Now (via the express builder) | `paypal`            | None needed                                                                                                                                                                                                                           |
| Standard | Pay Upon Invoice                         | *PayUponInvoice*³   | `billingAddress.country = "DE" and totalPrice.currencyCode = "EUR"`                                                                                                                                                                   |
| Local    | Bancontact (`Bancontact`)                | `bancontactcard`    | `billingAddress.country = "BE" and totalPrice.currencyCode = "EUR"`                                                                                                                                                                   |
| Local    | BLIK (`Blik`)                            | `blik`              | `billingAddress.country = "PL" and totalPrice.currencyCode = "PLN"`                                                                                                                                                                   |
| Local    | EPS (`Eps`)                              | `eps`               | `billingAddress.country = "AT" and totalPrice.currencyCode = "EUR"`                                                                                                                                                                   |
| Local    | iDEAL (`Ideal`)                          | `ideal`             | `billingAddress.country = "NL" and totalPrice.currencyCode = "EUR"`                                                                                                                                                                   |
| Local    | MyBank (`MyBank`)                        | *mybank*¹           | `billingAddress.country = "IT" and totalPrice.currencyCode = "EUR"`                                                                                                                                                                   |
| Local    | Przelewy24 (`P24`)                       | `przelewy24`        | `billingAddress.country = "PL" and (totalPrice.currencyCode = "EUR" or totalPrice.currencyCode = "PLN")`                                                                                                                              |

¹ Sepa, PayLater, PayPalCreditCard, AllButtons, Venmo, and MyBank don't have a commercetools Checkout key yet, so no UI defaults are provided at the moment in the Merchant Center. Some of these methods are supposed to be included in future commercetools releases and when the proper key will be available the Merchant Center reference will be set to match.

² Only one of Credit Card (`CardFields`) and Credit Card button (`PayPalCreditCard`) can work at the same time, and PayPal officially recommends Credit Card (`CardFields`). If you require Credit Card button (`PayPalCreditCard`), please consult your PayPal manager.

³ Pay Upon Invoice requires PayPal intent "Capture" and forces it even if the intent for connector is set to "Authorize" for all other methods. Also it has limitation for minimal and maximal cart price, which will be forced automatically.

Configure these via [payment integration predicates](https://docs.commercetools.com/checkout/payment-integration-predicates#predicate-syntax). The "Recommended predicate" column above shows a starting point for each method — real-world eligibility (e.g. Pay Later's exact country/currency pairing) can vary by merchant account and change over time, so verify against your own PayPal account before relying on it in production.

PayPal Express asks the buyer for a delivery address only when the cart has a shipping address (at least its country). Without one, the cart is treated as digital goods only. See [enabler/README.md](enabler/README.md#delivery-address-and-digital-goods) for how to configure it.

Venmo's browser/device support ([Safari on iOS or Chrome on Android; any browser on desktop](https://developer.paypal.com/v5/venmo/overview)) and Apple Pay's device/browser support are the exceptions the connector _does_ enforce itself, not something you need a predicate for — see `enabler/README.md`'s "Venmo eligibility is not enforced by the payment-method list" and [Apple Pay](enabler/README.md#apple-pay) sections for details.

**A practical way to check which of PayPal buttons based methods are actually enabled for your PayPal account** is to temporarily add the `AllButtons` method to your payment integration with no predicate — PayPal's own SDK only ever renders funding sources it currently considers eligible for that account/currency, so whichever of Sepa/PayLater/PayPalCreditCard/Venmo/etc. actually show up there are the ones genuinely available; anything missing was already ineligible before any predicate could help. Keeping the payment integration accurate is your responsibility: leave out entirely any method you don't intend to accept, and use the recommended predicate above for any conditional method you do want to offer.

#### Stored payment methods

Only credit cards can be stored and reused in Checkout mode. To enable it:

1. set `STORED_PAYMENT_METHODS_ENABLED=true` and optionally `STORED_PAYMENT_METHODS_PAYMENT_INTERFACE` (default `PayPal`) and `STORED_PAYMENT_METHODS_INTERFACE_ACCOUNT`;
2. give the processor's API client the additional `manage_payment_methods` scope;
3. make sure `cart.customerId` is set before Checkout is instantiated.

Changing the payment interface or interface account later means previously stored cards are no longer found and would need to be migrated manually. See [enabler/README.md](enabler/README.md#stored-cards-and-vaulting) for the Checkout behavior of stored cards.

## Technology Stack

The connector is written in TypeScript and npm is used as the package manager.

## Contributing

Feel free to contribute to the project by opening an issue.

## Additional information

See the [docs](docs) folder for the description of each module and further documentation.

### Limited Support: Multiple Shipping Mode

The connector provides limited support for the [`Multiple` shipping mode in commercetools](https://docs.commercetools.com/tutorials/multiple-shipping-addresses-methods) in legacy mode only. This feature is supported only for project level setting `"totalPriceDiscountDoesNotReduceExternalTax": false`,
prices `"type": "centPrecision"` (lineItem variant prices can be any type) and a specific set of Cart level settings listed below.

| Name                    | Value         |
| ----------------------- | ------------- |
| taxMode                 | Platform      |
| taxRoundingMode         | HalfEven      |
| taxCalculationMode      | LineItemLevel |
| discountTypeCombination | Stacking      |
| shippingMode            | Multiple      |

If your use case requires a different set of parameters, please request it by opening an issue or contacting us directly.

**Using this feature outside the supported parameter set is entirely at your own risk** — any issues arising from unsupported configurations are your responsibility to resolve.
