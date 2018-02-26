This page is for notes about 3DS2 flows with Payment Request API in mind. Questions? Ian Jacobs &lt;ij@w3.org&gt;.

# Example Request for Token Resulting from Strong Authentication 
<pre>
const methodData = [{
  supportedMethods: ["tokenized-card"],
  data: {
    supportedNetworks: ['mastercard','visa', 'amex', 'discover', 'jcb','unionpay'],
    supportedTypes: ['credit','debit'],
    keyProviderURL: 'https://pspKeyProvider.example/tokenizedCardPublicKey',
    strongAuth: ['3DS2', 'WebAuthN'], //Means: require one of 3DS2 or Web Authentication
  }
}];

const details = { ...total, etc.... };

new PaymentRequest(methodData, details);
</pre>

= 