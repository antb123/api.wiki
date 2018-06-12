## DEPOSIT

Tempo follows the Stellar deposit protocol with a couple of extensions..

[https://github.com/stellar/stellar-protocol/blob/master/ecosystem/sep-0006.md](https://github.com/stellar/stellar-protocol/blob/master/ecosystem/sep-0006.md)

a) Get the deposit server url

LIVE: https://tempo.eu.com/.well-known/stellar.toml

TEST: https://blue.tempo.eu.com/.well-known/stellar.toml


```
curl -s https://tempo.eu.com/.well-known/stellar.toml | grep DEPOSIT_SERVER
DEPOSIT_SERVER="https://api.tempo.eu.com/v1/deposit"
```

b) from the stellar.toml you have the deposit server address. You can use this to submit the get call to deposit some funds
```
curl -X GET  -d asset_code=EURT -d account_number=GA4GYS22FOQKWPQT7SSSBAHSJ3HWAGXZDBC3OWIBQOTQ42EUVDJW6VP6 -d email=atest@gmail.com https://api.tempo.eu.com/v1/deposit
```

### Request:
Name | Type | Description
-----|------|------------
`asset_code` | string | - must be one of EURT LKR XOF XAF (get the full list of supported currencies from the stellar.toml)
`account` | string | stellar address. If is funded already it must trust the proposed asset or the call will fail. According to the protocol if the address does not exist it will be created once the funds are received with the proper trust-lines in place.
`email` | string | (optional) helps identify the transfer and manage if there is an error.
`partner_code` | string | (optional) code for partner using system. If you are a tempo partner and are doing kyc 
yourself you will need to include this reference otherwise we will send a kyc email to unregistered depositers. Unless there is a partner code the name on the sending account should match the sending account name.
`partner_trans_ref` | string | (optional) partner transaction reference partner will replace the code.
`method` | string | (optional) method of deposit e.g. sepa, swift, card, cash, sofort, unistream: default sepa
`memo_type` | string | not used... but you can supply it (see stellar docs for types). We in general only support text
`memo` | string | (optional)- text you need in the resulting memo. For Partners that are using this as a client identifier this can be used instead of email.
`amount` | string | (optional) helps identify the transfer and manage if there is an error. If for example the user sends a transaction with no memo or email.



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
    "iban":  "FR76 1010 7002 3000 5220 3386 95",
    "bank":  "BRED BANQUE",
    "swift":  "BREDFRPPXXX",
    "code": "D201802280687CC5D",
    "url": "",
    "extra_info": "Maximum fee for SEPA is 5 EUR"
}
```

The code is separated from the text to make automation easier. The code may contain a url where to forward the user to do the payment. Currently this is not yet implemented




## DEPOSIT TYPES

**FOR SEPA** Send the funds from one of the many European countries that support sepa

**FOR CASH** - the client needs to go to one of the tempo agent locations and tell the agent they want to pay funds to "Crypto" and Stellar. Currently in development 

**FOR SWIFT** - the client needs to send to the bank specified in the result. 


**FOR UNISTREAM**

a) your client needs to go to unistream bank in one of the following countries and make a deposit to TEMPO FRANCE ANYWHERE
b) they go to https://tempo.eu.com and forward the funds to stellar

## ONCE THE SEPA or BANK WIRE IS RECEIVED
We check the code to ensure it matches correctly. We also check the amount and the name on the sending account to ensure it matches. The client should receive an email that payment was received if there is no partner_code. Typically once we receive payment the transaction should be sent off within 5-30 min to Stellar to the specified address.




