|Method|Endpoint             |
|------|---------------------|
|GET   |/queryAggregatedObject|
|GET   |/query|
|GET   |/queryMissedNotifications|

# Perform query on created aggregated object
    GET /queryAggregatedObject  
  
**Query parameters**:  
ID=\<documentID\>  
  
Examples of this endpoint using curl  

    curl -X GET -H "Content-type: application/json"  http://localhost:8090/queryAggregatedObject?ID=6acc3c87-75e0-4b6d-88f5-b1a5d4e62b43

# Perform freestyle query on created aggregated object
    GET /query

**Query parameters**:  

    request={
      "criteria" :{
        "aggregatedObject.id" : "<expectedAggrId>", 
        "aggregatedObject.gav.groupId" : "com.mycompany.myproduct"
      }
    }  
  
Examples of this endpoint using curl  
 
    curl -X GET -H "Content-type: application/json"  http://localhost:34911/query?request=%0A%7B%22criteria%22%20%3A%7B%22aggregatedObject.id%22%20%3A%20%226acc3c87-75e0-4b6d-88f5-b1a5d4e62b43%22%2C%20%22aggregatedObject.gav.groupId%22%20%3A%20%22com.mycompany.myproduct%22%7D%7D

# Query missed notifications  
    GET /queryMissedNotifications  
  
**Query parameters**:  
SubscriptionName=<Subscription Name/Subscription ID>  
  
Examples of this endpoint using curl  

    curl -X GET -H "Content-type: applocalhost:39835/queryMissedNotifications?SubscriptionName=Subscription_1

