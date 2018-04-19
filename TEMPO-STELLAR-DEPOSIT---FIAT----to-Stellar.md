## DEPOSIT

Tempo follows the Stellar deposit protocol with a couple of extensions..

[https://github.com/stellar/stellar-protocol/blob/master/ecosystem/sep-0006.md](https://github.com/stellar/stellar-protocol/blob/master/ecosystem/sep-0006.md)

a) get https://tempo.eu.com/.well-known/stellar.toml
```
curl -s https://tempo.eu.com/.well-known/stellar.toml | grep DEPOSIT_SERVER
DEPOSIT_SERVER="https://api.tempo.eu.com/v1/deposit"
```

b) from the stellar.toml you have the deposit server address. You can use this to submit the get call to deposit some funds
```
curl -X GET  -d asset_code=EURT -d account_number=GA4GYS22FOQKWPQT7SSSBAHSJ3HWAGXZDBC3OWIBQOTQ42EUVDJW6VP6 -d email=atest@gmail.com https://api.tempo.eu.com/v1/deposit
```
### required
**asset_code** - must be one of EURT LKR XOF XAF (get the full list of supported currencies from the stellar.toml)

**account_number** - stellar address. If is funded already it must trust the proposed asset or the call will fail. According to the protocol if the address does not exist it will be created once the funds are received with the proper trust-lines in place.

**email** - email contact of the depositing person in the event there is an issue. If there is a partner_code this is not required otherwise it is required.  This is used to validate registration with tempo. If an existing user wants to deposit to a new stellar address this could trigger a kyc process.



### Result:
The resulting json should look like:
```
{
    "max_amount": 50000.0,
    "fee_percent": 0,
    "fee_fixed": 1.98,
    "min_amount": 1.98,
    "how": "Send sepa payment to BRED BANQUE IBAN: FR76 1010 7002 3000 5220 3386 959, BIC BREDFRPPXXX with the NOTE field containing D201802280687CC5D.",
    "eta": 43200,
    "code": "D201802280687CC5D",
    "url": "",
    "extra_info": "Maximum fee for SEPA is 5 EUR"
}
```

The code is separated from the text to make automation easier. The code may contain a url where to forward the user to do the payment. Currently this is not yet implemented


### Optional but recommended:
We highly recommend you submit the following fields:

**amount** - amount of deposit which helps identify the transfer and manage if there is an error optional

### Very optional

**method** - method of deposit e.g. sepa, card, cash, sofort, unistream: default sepa

**memo_type** - not used... but you can supply it (see stellar docs for types). We in general only support text

**memo** - text you need in the resulting memo. For Partners that are using this as a client identifier this can be used instead of email.

**partner_code** - if you are a tempo partner and are doing kyc yourself you will need to include this reference otherwise we will send a kyc email to unregistered depositers. Unless there is a partner code the name on the sending account should match the sending account name.

## DEPOSIT TYPES

**FOR SEPA** deposit you can initiate it yourself but in general it is initiated by the client who sends to tempo's account the suggested funds

**FOR CASH** - the client needs to go to one of the tempo agent locations and tell the agent they want to pay funds to "Online" and Stellar. They will need to provide the code as the 

**FOR UNISTREAM**

a) your client needs to go to unistream bank in one of the following countries and make a deposit to TEMPO FRANCE ANYWHERE
b) they go to https://tempo.eu.com and forward the funds to stellar

**SEPA or BANK WIRE RECEIVED**
We check the code to ensure it matches and amount and the name on the sending account to ensure it matches. The client should receive an email that payment was received to client unless that is disabled. Typically once we receive payment the transaction should be sent off within 5-30 min to Stellar




