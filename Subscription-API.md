This lists all endpoints available for subscriptions.

|Method|Endpoint               |Requires Authentication|
|------|-----------------------|-----------------------|
|POST  |/subscriptions         |yes                    |
|GET   |/subscriptions/\<name\>|no                     |
|PUT   |/subscriptions         |yes                    |
|DELETE|/subscriptions/\<name\>|yes                    |
|GET   |/subscriptions         |no                     |

Example of a subscription:
```
[
  {
    "created": "2018-08-13",
    "notificationMeta": "http://127.0.0.1:3000/ei/test_subscription_rest",
    "notificationType": "REST_POST",
    "restPostBodyMediaType": "application/x-www-form-urlencoded",
    "notificationMessageKeyValues": [
      {
        "formkey": "e",
        "formvalue": "{parameter: [{ name: 'jsonparams', value : to_string(@) }, { name: 'runpipeline', value : 'mybuildstep' }]}"
      }
    ],
    "repeat": false,
    "requirements": [
      {
        "conditions": [
          {
            "jmespath": "gav.groupId=='com.mycompany.myproduct'"
          },
          {
            "jmespath": "testCaseExecutions[?testCase.conclusion == 'SUCCESSFUL' && testCase.id=='TC5']"
          }
        ],
        "type": "ARTIFACT_1"
      },
      {
        "conditions": [
          {
            "jmespath": "gav.groupId=='com.mycompany.myproduct'"
          },
          {
            "jmespath": "testCaseExecutions[?testCaseStartedEventId == '13af4a14-f951-4346-a1ba-624c79f10e98']"
          }
        ],
        "type": "ARTIFACT_1"
      }
    ],
    "subscriptionName": "Subscription_Test",
    "userName": "ABC"
  }
]
```

## Create subscriptions

    POST /subscriptions

Curl command example

    curl -X POST -H "Content-type: application/json" --data @<path to file> http://<host>:8090/subscriptions


## Get subscriptions for the given names

Get a single specific subscription or get multiples subscriptions with a comma separated list to the same endpoint

    GET /subscriptions/<name>
    GET /subscriptions/<name>,<name>,<name>

Curl command example

    curl -X GET -H "Content-type: application/json"  http://<host>:8090/subscriptions/<name>,<name>,<name>

## Update subscriptions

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

    GET /subscriptions

Curl command example

    curl -X GET -H "Content-type: application/json"  http://<host>:8090/subscriptions