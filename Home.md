**STATUS**: This is a draft. Questions? Ian Jacobs ij@w3.org or Manash Bhattacharjee.

The mission of the 3DS2 task force is to make it easier for merchants to support EMV® 3D Secure authorization through Payment Request API.

# Problem Statement

EMV 3-D Secure is a messaging protocol developed by EMVCo to enable users to authenticate themselves with their card issuer when making card-not-present (CNP) e-commerce purchases. It is designed to prevent unauthorized CNP transactions and to protect the payment ecosystem from CNP-related fraud.

There are several reasons a merchant may wish to support 3DS 2, including (but not limited to):

* To reduce CNP-related fraud.
* To increase approval rates.
* It is required by Central Bank mandate (e.g., in India)

However, current ecosystem limitations raise obstacles to adoption:

* Merchants need to integrate custom code and specialized UX elements; this integration can be complex.
* Users may be required to authenticate multiple times, adding friction to checkout.

# Initial call
* [SCHEDULED](https://lists.w3.org/Archives/Public/public-payments-wg/2017Dec/0023.html): 11 January 2018, 10:00 ET

# Resources 

* [Gildas initial work on flows](https://github.com/lyra-labs/poc-w3c-webpayments/wiki/3DSecure-and-PRAPI)