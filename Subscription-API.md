This lists all endpoints available concerning subscriptions.

|Endpoint             |Method|
|---------------------|------|
|/subscriptions       |POST  |
|/subscriptions/{name}|GET   |
|/subscriptions       |PUT   |
|/subscriptions/{name}|DELETE|
|/subscriptions       |GET   |

## Create a subscription

    POST /subscriptions

Curl command

    curl -X POST -H "Content-type: application/json" --data @<path to file> http://<host>:8090/subscriptions

## Get subscriptions for the given names separated by comma(,)

    GET /subscriptions/<name>

Curl command

    curl -X GET -H "Content-type: application/json"  http://<host>:8090/subscriptions/<name>