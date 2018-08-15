|Method|Endpoint               |Authentication|
|------|-----------------------|--------------|
|POST  |/subscriptions         |yes           |
|GET   |/subscriptions/\<name\>|no            |
|PUT   |/subscriptions         |yes           |
|DELETE|/subscriptions/\<name\>|yes           |
|GET   |/subscriptions         |no            |

## Create subscriptions

Takes the subscription rules, the name for subscription and the user name of the person registering this subscription and saves the subscription in subscription database. The subscription name needs to be unique. Multiple subscriptions may be sent through a json array.

    POST /subscriptions

Curl command example

    curl -X POST -H "Content-type: application/json" --data @<path to file> http://<host>:8090/subscriptions

Example of a subscription:
```
[
  {
    ..Subscription 1..
  },
  {
    ..Subscription 2..
  }
]
````

## Get subscriptions for the given names

Get a single specific subscription or get multiples subscriptions with a comma separated list to the same endpoint

    GET /subscriptions/<name>
    GET /subscriptions/<name>,<name>,<name>

Curl command example

    curl -X GET -H "Content-type: application/json"  http://<host>:8090/subscriptions/<name>,<name>,<name>

## Update subscriptions

Modify existing Subscriptions based on subscriptionName. Multiple subscriptions may be sent through a json array.

    PUT /subscriptions

Curl command example 

    curl -X PUT -H "Content-type: application/json"  --data @<path to json file> http://<host>:8090/subscriptions

## Delete subscriptions for the given names

Delete a single specific subscription or delete multiples subscriptions with a comma separated list to the same endpoint

    DELETE /subscriptions/<name>
    DELETE /subscriptions/<name>,<name>,<name>

Curl command example

    curl -X DELETE -H "Content-type: application/json"  http://<host>:8090/subscriptions/<name>

## Get all subscriptions

Retrieves all the subscriptions

    GET /subscriptions

Curl command example

    curl -X GET -H "Content-type: application/json"  http://<host>:8090/subscriptions