# 3DS2 flow requirements

* Issuer must perform risk analysis using data about merchant, transaction, cardholder environment
* Issuer must perform SCA (when step-up required) 

Deployment options:
* Merchants can implement 3DS2 flows without requiring new browser capability or payment handler capability. However, to improve the UX, does it make sense to constrain the issuer-provided SCA content to the dimensions and location of the sheet?
* Payment handlers can implement 3DS2 flows if they have the necessary data (e.g., a signal to do 3DS2, data the merchant, etc.). When required, the SCA content would be displayed in the dimensions of the payment handler window.
* Browsers unlikely to initiate risk analysis natively (due to user privacy issues) and unlikely to display SCA content natively in the sheet (for security reasons).

# Browser-centric ideas

Goals:
* Frictionless after one SCA
# 3DS2 flow requirements
* Don't fingerprint user device
* Don't change liability landscape
* Enable open source implementation
