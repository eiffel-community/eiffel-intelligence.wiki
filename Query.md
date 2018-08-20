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
It is possible to query for documents using freestyle queries. These freestyle queries are plain mongoDB queries, you can read more about that [here](https://docs.mongodb.com/manual/tutorial/query-documents/).

    POST /query

**Body (application/json)**:  

    {  
      "criteria": <MongoDB query>  
      "options": <MongoDB query> // This one is optional
    }  
  
Examples of this endpoint using curl  
 
    curl -X POST -H "Content-type: application/json"  --data @Body.json http://localhost:34911/query
    
Examples of criterias:  
``` javascript
// This returns all objects where the aggregatedObject.testCaseExecutions.outcome.id is"TC5"  
// or aggregatedObject.testCaseExecutions.outcome.id is "TC6" and "aggregatedObject.gav.groupId"  
// is "com.mycompany.myproduct".
{
  "criteria": {
    "$or": [
      {
        "aggregatedObject.testCaseExecutions.outcome.id":"TC5"
      }, {
        "aggregatedObject.testCaseExecutions.outcome.id":"TC6"
      }
    ],
    "aggregatedObject.gav.groupId":"com.mycompany.myproduct"
  }
}
```

``` javascript
// This returns all objects where TC5 succeeded in 
// the array testCaseExecutions and aggregatedObject.gav.groupId is "com.mycompany.myproduct".
// Options section is optional.

{
  "criteria": {
    "aggregatedObject.testCaseExecutions": {
      "$elemMatch": {
        "outcome.conclusion": "SUCCESSFUL",
        "outcome.id": "TC5"
      }
    }
  },
  "options": {
    "aggregatedObject.gav.groupId": "com.mycompany.myproduct"
  }
}

```
# Query missed notifications  
    GET /queryMissedNotifications  
  
**Query parameters**:  
SubscriptionName=<Subscription Name/Subscription ID>  
  
Examples of this endpoint using curl  

    curl -X GET -H "Content-type: applocalhost:39835/queryMissedNotifications?SubscriptionName=Subscription_1

