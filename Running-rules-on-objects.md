Before deploying a new instance of Eiffel Intelligence it is good to test the desired rules that they give the desired outcome. Therefore it is possible to test the rules on a test instance of Eiffel Intelligence. This means that this instance needs to be dedicated to only testing rules and it can be one per company,organization or department. The property controlling this feature should be set to true:

    testaggregated.enabled: true

In this way every user testing will get its own test space that will be removed after feedback to the user.



## Test Rule on given Event

    POST /rules/rule-check

Query parameters:  
**rule**=<[JMESPATH Expression](http://jmespath.org/specification.html#identifiers)>  

Body (application/json)  
<[Eiffel Event](https://github.com/eiffel-community/eiffel)>

Examples of this endpoint using curl  

    curl -X POST -H "Content-type:application/json" --data @EiffelArtifactCreatedEvent.json http://localhost:8090/rules/rule-check?rule=%7Bid%3Ameta.id%2Ctype%3Ameta.type%2Ctime%3Ameta.time%2Cgav%3Adata.gav%2CfileInformation%3Adata.fileInformation%2CbuildCommand%3Adata.buildCommand%7D

## Test a list of Rules on given list of events

    POST /rules/rule-check/aggregation

Body (application/json)  
 
    {  
       "listEventsJson": <Eiffel Events>,  
       "listRulesJson":  <Rules>  
    }  

Examples of this endpoint using curl  

    curl -X POST -H "Content-type: application/json"  --data @body.json  http://localhost:8090/rules/rule-check/aggregation
