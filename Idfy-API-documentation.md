## Statuscodes
* 200 OK: Everything worked as expected.
* 201 Created: New resource is created for example a new document for signing
* 400 Bad request: The request was unacceptable, often due to missing a required parameter, or parameter not following given restrictions.
* 401 Unauthorized: Not authorized for this API
* 402 Payment Required: When trying to access an endpoint that are not in your current subscription. Contact sales@idfy.io.
* 403 Forbidden: Not correct scope/access to this resource
* 429 Too Many Requests: The API have built in throttling to prevent any singel customer taking the API down.
* 50x Server errors: Something is wrong on the Idfy servers or the hosting environment.

## Formats
The Idfy API only support json format at the time beeing. All request must use the Content-type header set top application/json. The json will use camelCasing. All request must use the UTF-8 encoding.

## Idempotent Requests
The APIs supports idempotency for safely retrying requests without accidentally performing the same operation twice. For example, if a request to create a new document fails due to a network connection error, you can retry the request with the same ExternalRef key to guarantee that only a single charge is created.

## Compatibility
The Idfy API do change from time to time, but all changes will follow strict rules in order to keep the API's backward compatible. All new fields will be optional never required and if large changes are required a new endpoint will be created or a new API.
If an API are to be deprecated all customers will be given notice well in advance and not shutdown until all customers have converted to the new API's.

## Pagination (linked lists)
When using paging the list will be wrapped in a linked list object with a NextLink (the next page in the data set) and a totals link giving the totalt number of dataset that are in the query. The list contains the data in the result.
Example:
```json
{
  "NextLink": "https://id.signere.no/api/history/1dd0f6f9-4221-4604-8516-a30f00aef4e5/filter?year=2017&month=0&day=0&skip=1",
  "TotalLinks": 5,
  "List": [
    {
      "Id": "2519011552909132317BrJ6VqOrcBYfwmgQ2eypM5XP7DEbCm8",
      "Name": "Bruce Wayne",
      "Status": "SUCCESS",
      "ClientIp": "192.168.1.1",
      "UserAgent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/58.0.3029.110 Safari/537.36",
      "IdentityProviderType": "NO_BANKID_WEB",
      "Language": "NO",
      "Externalid": "gtWEH8euBHeSWPTcjwB0Bg5o1mjsH106wmjTDMxoFnadzvNSsnSSY0zbJTpy",
      "Timestamp": "2017-07-19T18:29:53.7550972Z",
      "iFrame": false,
      "SocialSecurityNumber": false
    },
    {
      "Id": "2519011552909132317BrJ6VqOrcBYfwmgQ2eypM5XP7DEbCm8",
      "Name": "Joker",
      "Status": "ERROR",
      "ClientIp": "192.168.1.1",
      "UserAgent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/58.0.3029.110 Safari/537.36",
      "IdentityProviderType": "FI_TUPAS",
      "Language": "NO",
      "Externalid": "gtWEH8euBHeSWPTcjwB0Bg5o1mjsH106wmjTDMxoFnadzvNSsnSSY0zbJTpy",
      "Errorcode": "TIMEOUT",
      "Timestamp": "2017-07-19T18:29:53.7550972Z",
      "iFrame": false,
      "SocialSecurityNumber": false
    }
  ]
}
```

## Events
The following Idfy API's support events: sign, merchantsign, e-seal, form. These events can come in 3 different ways:

### Webooks 
When creating the request a webhook url could be added and events will be sent to that url. The webhook expects a response with statuscode 200 or else a retry will be used. Idfy will retry the webhook once every 10 minutes the first 6 hours, and once every 30 minute the next 42 making it 48 hour window total.
The webhook will be on the following format:
```json
{
  "Event": "PartialSigned",
  "EventData": 
  {
     "DocumentId": "a510c76c-0574-42c8-95a0-8a48d1162faf",
     "ExternalRef": "adasgafasdfasdf",
     "SignerId": "80161bd3-36d9-4ad2-9b65-4141f4c43a15"
  }
  
}
```
**Write something on how to validate webhook requests**

The event data is different for each event, se the [Event](https://events.idfy.io) API for more details about the different events.

### .NET Event client
This client uses Azure Servicebus and the Open Source message bus Rebus to subscribe to event messages. This comes in the form of a Nuget package that could be included in your solution. For more details go to the Event client [github repository](https://github.com/idfy-io/Idfy.Events.Client).

### Rest Event API
The REST API allows for fetching of events in bulk (100 at the time), when the events have been processed on your end the messages have to be marked as processed. If the events are not marked as processed within 10 minutes they will be allowed to be fetched again. This API supports multiple workers fetching events at the same time. 

Use case: When integration Idfy services into environments that do not expose a webserver for Webhooks or want a guaranteed delivery of events
See the [Event](https://events.idfy.io) API for more information. 

## Error handling
The Idfy API's uses standard HTTP codes to indicate the success or failure of an API request. In general, codes in the 2xx range indicate success, codes in the 4xx range indicate an error that failed given the information provided (e.g., a required parameter not included etc.), and codes in the 5xx range indicate an error with Idfy servers or hosting environment (these are rare). 

**Slettan fyll ut litt her**

### Request IDs
Each API request has an associated request identifier. You can find this value in the response headers, under Request-Id. You will also be able to use this to search in the logs in the Idfy dashboard. If you need to contact us about a specific request, providing the request identifier will ensure the fastest possible resolution.
