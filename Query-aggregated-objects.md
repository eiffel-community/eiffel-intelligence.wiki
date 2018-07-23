Query aggregated objects can be done using two endpoints.

## The first endpoint uses a free style query syntax used by MongoDB.

1. The criteria can be passed as URL parameter 

        http://<host adress>:<host port>/query?request="testCaseExecutions.testCase.verdict:PASSED,testCaseExecutions.testCase.id:TC5,id:6acc3c87-75e0-4b6d-88f5-b1a5d4e62b43"

## The second endpoint is more strict and the user must provide the id of the event that started the aggregated object.

    http://<host adress>:<host port>/queryAggregatedObject?ID=6acc3c87-75e0-4b6d-88f5-b1a5d4e62b43