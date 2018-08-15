|Method|Endpoint             |
|------|---------------------|
|GET   |/queryAggregatedObject|
|POST   |/query|
|GET   |/queryMissedNotifications|

# Perform query on created aggregated object
    GET /queryAggregatedObject  
  
**Query parameters**:  
ID=\<documentID\>  
  
Examples of this endpoint using curl  

    curl -X GET -H "Content-type: application/json"  http://localhost:8090/queryAggregatedObject?ID=6acc3c87-75e0-4b6d-88f5-b1a5d4e62b43

# Perform freestyle query on created aggregated object
    POST /query

**Body (application/json**:  

    {  
      "criteria": <[MongoDB query](https://docs.mongodb.com/manual/tutorial/query-documents/)>
    }  
  
Examples of this endpoint using curl  
 
    curl -X POST -H "Content-type: application/json"  --data @Body.json http://localhost:34911/query
  
It is possible to query for documents using plain mongodb queries.  
Examples of such criterias:  
``` javascript
// This returns all objects where the verdict is PASSED
// and the test case id is either TC5 or TC6. 
{
   "criteria":{
      "testCaseExecutions.testCase.verdict":"PASSED",
      "$or":[
         {
            "testCaseExecutions.testCase.id":"TC5"
         },
         {
            "testCaseExecutions.testCase.id":"TC6"
         }
      ]
   }
}
```

``` javascript
// This returns all objects where TC5 succeeded in 
// the array testCaseExecutions

{
  {
    "criteria": {
      "aggregatedObject.testCaseExecutions": { 
        "$elemMatch": { 
          "outcome.conclusion": "SUCCESSFUL", 
          "outcome.id": "TC5"
        }
      }
    }
  }
}
```
# Query missed notifications  
    GET /queryMissedNotifications  
  
**Query parameters**:  
SubscriptionName=<Subscription Name/Subscription ID>  
  
Examples of this endpoint using curl  

    curl -X GET -H "Content-type: applocalhost:39835/queryMissedNotifications?SubscriptionName=Subscription_1

