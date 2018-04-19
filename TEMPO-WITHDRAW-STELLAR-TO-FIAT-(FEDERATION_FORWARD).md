## WITHDRAWL

Tempo follows the Stellar federation forward protocol with a couple of extensions..

Federation is typically used for name lookups but it is also used for CRYPTO to FIAT conversions stellar documentation is located in two places:

[https://www.stellar.org/developers/guides/concepts/federation.html](https://www.stellar.org/developers/guides/concepts/federation.html)

and here

[https://github.com/stellar/stellar-protocol/blob/master/ecosystem/sep-0002.md](https://github.com/stellar/stellar-protocol/blob/master/ecosystem/sep-0002.md)

a) Get the federation server url

LIVE: https://tempo.eu.com/.well-known/stellar.toml

TEST: https://blue.tempo.eu.com/.well-known/stellar.toml

```
curl -s https://tempo.eu.com/.well-known/stellar.toml | grep FEDERATION_SERVER
FEDERATION_SERVER="https://api.tempo.eu.com/v1/federate"
```

b) from the stellar.toml you have the federation server server address. The result you will receive the address where you can withdraw funds
```
curl -X GET -d blah=test https://api.tempo.eu.com/v1/federate
```
### fields
        
Name | Type | Description
-----|------|------------
`type` | string | typically type is forward or name req:type choices=['name', 'id', 'forward']
`q` | string | (optional) string to look up if this is a name lookup otherwise blank
`forward_type` | string | (optional) typically type is the type of forward choices=['bank_account', 'cash', 'crypto']
`account` | string | (optional) account number'
`iban` | object | (optional) iban field is required if forward_type=bank_account and destination is the sepa eurozone: req: amount', type=iban_no
`country` | string | (optional) country that in iso2 format
`email` | string | (optional) email - useful on errors
`partner_code` | string | (optional) partner_code - used by tempo partners
`receiver_name` | string | (optional) receiver name on the account. Required if partner_code is blank
`memo_type` | string | (optional) memo type: req: memo_type (see stellar docs for types)


### RESPONSE

```
{
  "stellar_address": <username*domain.tld>,
  "account_id": <account_id>,
  "memo_type": <"text">
  "memo": <memo to attach to any payment. if "hash" type then will be base64 encoded> 
}
```

### EXAMPLE NAME LOOKUP
```
curl -X GET -d type=name -d q=in*tempo.eu.com https://api.tempo.eu.com/v1/federate

{
    "stellar_address": "in*tempo.eu.com",
    "account_id": "GBTPRPPKDWFZTWMOPNG6OLVU3HYUEIP7OOWQZRRJ72E72GY6UDMOZEUR"
}

```
### EXAMPLE EU CASH OUT
```
curl -X GET -d type=forward -d q=in*tempo.eu.com https://api.tempo.eu.com/v1/federate

{
    "stellar_address": "in*tempo.eu.com",
    "account_id": "GBTPRPPKDWFZTWMOPNG6OLVU3HYUEIP7OOWQZRRJ72E72GY6UDMOZEUR"
}

```


