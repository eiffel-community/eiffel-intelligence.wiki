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
// This returns all objects where the object.testCaseExecutions.outcome.id is"TC5"  
// or object.testCaseExecutions.outcome.id is "TC6" and "object.gav.groupId"  
// is "com.mycompany.myproduct".
 
{
  "criteria": {
    "$or": [
      {
        "object.testCaseExecutions.outcome.id":"TC5"
      }, {
        "object.testCaseExecutions.outcome.id":"TC6"
      }
    ],
    "object.gav.groupId":"com.mycompany.myproduct"
  }
}
```

``` javascript
// This returns all objects where TC5 succeeded in 
// the array testCaseExecutions and object.gav.groupId is "com.mycompany.myproduct".
// Options section is optional.

{
  "criteria": {
    "object.testCaseExecutions": {
      "$elemMatch": {
        "outcome.conclusion": "SUCCESSFUL",
        "outcome.id": "TC5"
      }
    }
  },
  "options": {
    "object.gav.groupId": "com.mycompany.myproduct"
  }
}

```
NOTE: It should be noted that "object" is a key word.  It is replaced dynamically in the code, and is configured in the application.properties file. e.g.,In string "object.testCaseExecutions.outcome.id", substring "object" is a key word.

# Query missed notifications  
    GET /queryMissedNotifications  
  
**Query parameters**:  
SubscriptionName=<Subscription Name/Subscription ID>  
  
Examples of this endpoint using curl  

    curl -X GET -H "Content-type: applocalhost:39835/queryMissedNotifications?SubscriptionName=Subscription_1

