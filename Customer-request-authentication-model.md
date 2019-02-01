# DealIN platform customer request authentication/authorization flow
## Valid JWT
![](https://github.com/judeebene/dealin_docs/blob/master/auth-valid-jwt.png)
## Invalid JWT, use of wallet password
![](https://github.com/judeebene/dealin_docs/blob/master/auth-invalid-jwt.png)
## General principles regarding the DealIN customer app. wallet password
- The current version of the customer app. uses the cryptography scheme of the EOS blockchain (two key pairs (owner public/private, active public/private, and a human readable EOS account name)
- The local EOS wallet on the customer app. is where the owner and active private keys are maintained.
- The local EOS wallet on the customer app. is protected by a password.
- The local EOS wallet should be locked after a specified amount of time.
- The local EOS wallet is unlocked using the local wallet password.
- The EOS active public key of the customer is registered on Cognito during onboarding such that Cognito will be the authentication provider, using this active public key. 