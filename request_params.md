This page is for notes about 3DS2 flows with Payment Request API in mind. Questions? Ian Jacobs &lt;ij@w3.org&gt;.

# Example Request for Token Resulting from Strong Authentication 
<pre>
const methodData = [{
  supportedMethods: ["tokenized-card"],
  data: {
    supportedNetworks: ['mastercard','visa', 'amex', 'discover', 'jcb','unionpay'],
    supportedTypes: ['credit','debit'],
    keyProviderURL: 'https://pspKeyProvider.example/tokenizedCardPublicKey',
    strongAuth: ['3DS2', 'U2F'], //Means: require one of 3DS2 or FIDO U2F
  }
}];

const details = { ...total, etc.... };

new PaymentRequest(methodData, details);
</pre>

# U2F Flow with third party payment app from issuing bank

* User selects Web-based payment app from <code>mybank.com</code> (issuing bank).
* Mybank.com uses [Web Authentication API](https://w3c.github.io/webauthn/) to authenticate the user.
* Payment app returns [W3C tokenized card payment data](https://w3c.github.io/webpayments-methods-tokenization/index.html) in response, which includes issuer-generated cryptogram, part of subsequent authorization request.
