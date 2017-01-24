---
 STATUS
---

Now that we have a transfer we need to tell the sender if it is paid or not

Here is an example of calling the api using json 
```javascript
{
    "trans_ref": "TEA048968001040",
}



```

result:
```javascript
{
    "agent_trans_ref": null, 
    "benef_trans_ref": "TEC048964001036", 
    "compliance_check_required": "f", 
    "status": "AGENT_OK", 
    "trans_ref": "TEC048964001036", 
    "url": "/v1/status"
}
```

`curl -H "Content-Type: application/json" -vX POST -d @status.json https://api.tempo.eu.com/v1/status -u test_GGs4loCDSGp8o6lu6n42:`

where -u is the basic authentication key

or
```
curl http://api.tempo.eu.com/v1/status -d trans_ref=TEA048968001040 -u test_GGs4loCDSGp8o6lu6n42:

```

Normally there are 5 status results:
- HQ_OK - queued but not sent
- SENT_FOR_PAY -available for pickup in the country or in the process of being sent to the account
- PAID - confirmed that this has been picked up or the account has been credited
- ERROR - Error on the transaction
- ABORTED - transaction is being held for review

response:
```
 HTTP/1.0 200 OK
Content-Type: application/json
...


```

in the event of an error:



```
curl http://api.tempo.eu.com/v1/status -d trans_ref=TEA048968003040 -u test_GGs4loCDSGp8o6lu6n42:

HTTP/1.0 400 BAD REQUEST
Content-Type: application/json
...
{
    "message": "No transaction found", 
    "status": "FAIL", 
    "url": "/v1/status"
}



```




[main doc](api_doc.md)  
[sender](sender.md)  
[receiver](receiver.md)  
[transfer](transfer.md)  
[status](status.md)  