#TEMPO API V1 BETA


##Background of the api:

The TEMPO API leverages  [REST](https://en.wikipedia.org/wiki/Representational_state_transfer). The api is a rest + json or rest/json api. This means you can submit your queries using by adding the http header: "Content-Type: application/json" or simply as a form using post.

Our API has standard, resource-oriented URLs, and uses HTTP response codes to indicate API errors. 
We use built-in HTTP features, like HTTP authentication and HTTP verbs, which are understood by most off-the-shelf HTTP clients. We support cross-origin resource sharing, and so allow you to interact securely with our API from a client-side app. You should never expose your secret API key in any public website's client-side code. JSON is returned by all API responses, including errors.

To make the API as explorable as possible, accounts have test mode and live mode API keys. There is no "switch" for changing between modes, just use the appropriate key to perform a live or test transaction. Requests made with test mode credentials never hit the banking networks and incur no cost.

Authenticate your account when using the API by including your secret API key in the request. Your API keys carry many privileges, so be sure to keep them secret! Do not share your secret API keys in publicly accessible areas such GitHub, client-side code, and so forth.

All API requests must be made over HTTPS. Calls made over plain HTTP will fail. API requests without authentication will also fail. For now with the exception of pricing calls.

TEMPO uses conventional HTTP response codes to indicate the success or failure of an API request. In general, codes in the 2xx range indicate success, codes in the 4xx range indicate an error that failed given the information provided (e.g., a required parameter was omitted, a charge failed, etc.), and codes in the 5xx range indicate an error with Stripe's servers (these are rare). 

Not all errors map cleanly onto HTTP response codes, however. When a request is valid but does not complete successfully we also include a status field in the response json that will contain either 'SUCCESS' or 'FAIL'.

+200 - OK    Everything worked as expected.

+400 - Bad Request   The request was unacceptable, often due to missing a required parameter. Check the json message field for more details

+401 - Unauthorized  No valid API key provided.

+402 - Request Failed    The parameters were valid but the request failed.

+404 - Not Found The requested resource doesn't exist.

+409 - Conflict  The request conflicts with another request 

+429 - Too Many Requests Too many requests hit the API too quickly. We recommend an exponential backoff of your requests.

+500, 502, 503, 504 - Server Errors  Something went wrong on the back end. (rare)
 
 
[main doc](api_doc.md)
[sender](sender.md)
[receiver](receiver.md)
[transfer](transfer.md)

For example in curl:

`curl -u test_GGs4loCDSGp8o6lu6n42: -H "Content-Type: application/json" -vX POST -d @transfer.json https://api.tempo.eu.com/v1/transfer
`

or 

`curl https://api.tempo.eu.com/v1/prices -d source_country=02 -d destination_country=990`


We are using http basic authentication. You should receive your test or live authentication key prior to using the api. To receive your api key please email support@tempo.eu.com or open a ticket.

##Verification of connection:

`curl test_GGs4loCDSGp8o6lu6n42: https://api.tempo.eu.com/v1/hello
`

##Static data

There are two files json files that contain static data regarding the tempo payout countries.

##countries.json

`curl https://api.tempo.eu.com/countries.json`
```javascript
{
"source_countries": [{"iso_code": "at", "country_id": "06", "name": "Austria"},...]
"destination_countries": [{"iso_code": "al", "country_id": "987",...]
}
```


You will currently need the country_id to do the pricing calls. In v2 of our API we will remove this requirement. Country numbers under 500 are normally source countries.

##countrymap.json

`curl https://api.tempo.eu.com/countrymap.json`

results:

```javascript
[
    {
        "country_id": "987", 
        "api_enabled": "y",
        "country_type": "destination_country", 
        "destination_currencies": [
            "ALL", 
            "EUR"
        ], 
        "iso_code": "al", 
        "name": "Albania", 
        "service_levels": [
            {
                "name": "Instant", 
                "value": 1
            }
        ], 
        "transfer_types": [
            {
                "name": "Cash Collection", 
                "value": "Cash Collection"
            }
        ]
    }, 

...
]
```

please note that only api_enabled=y countries are currently available via the api v1. v1.1 will payout options.



##Prices:

Input fields:

destination_country    required

Optional:

+ source_country        default=01

+ destination_country   required

+ source_amount         default=1000

+ destination_currency

+ promo_code            default=''

+ amount_type           default=SOURCE (DESTINATION)

+ service_level         default=1

+ transfer_type         default='Account'

e.g.
`curl https://api.tempo.eu.com/v1/prices -d destination_country=990`

Currently the pricing api does not have authentication. In the future it may be added.


##API calls for customers and transactions:

+ 3 calls for creation

+ 1 call for status retrieval

+ 1 call for transaction cancellation

R = Required

R/A = Required on account payouts

##1) sender (remitter):
  https://api.tempo.eu.com/v1/sender

  Required fields:
  - member_id
  - firstname R
  - lastname R
  - dob R YYYY-MM-DD  18 < age < 105
  - gender R male/female
  - address1 R
  - address2
  - state
  - city R
  - postcode R
  - country R
  - email R
  - mobile R required with +CC international E.164 format
  - nationality R nationality of sender iso2 e.g. FR
  - occupation R
  - annual_income
  - id_type R 1 -> passport,type 2 -> national id
  - id_details R the passport no or id number
  - id_expiry R iso date: YYYY-MM-DD. pls validate expiry prior to submit

more information: [sender](sender.md)

##2) receiver (beneficiary):
  https://api.tempo.eu.com/v1/receiver

  fields:
  - remitter_id
  - firstname R
  - lastname R
  - dob 
  - gender 
  - address1 R
  - city R
  - state
  - postcode
  - country R
  - email 
  - mobile R
  - account_number R/A
  - bank R/A
  - bank_branch R/A
  
Please note that for account payouts the bank and account is attached to the recipient not the transfer.

more information: [receiver](receiver.md)


##3) transfer
  https://api.tempo.eu.com/v1/transfer

  Fields:
  - remitter_id R
  - trans_type R
  - source_country R
  - source_currency R
  - dest_currency R
  - destination_country R
  - amount_to_send R
  - beneficiary_id R
  - purpose
  - payment_method R
  - service_level
  - beneficiary_account R/A

more information: [transfer](transfer.md)
 
##3) status
  https://api.tempo.eu.com/v1/status

  Fields:
  - trans_ref R

more information: [status](status.md)

##3) cancel
  https://api.tempo.eu.com/v1/cancel

  Fields:
  - trans_ref R


more information: [cancel](cancel.md)

 
+ [main doc](api_doc.md) 
+ [sender](sender.md) 
+ [receiver](receiver.md) 
+ [transfer](transfer.md) 
+ [status](status.md) 
+ [cancel](cancel.md)
