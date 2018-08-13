## Test Rule on given Object

    POST /rules/rule-check

Query parameters:  
**rule**=<[Rule](https://github.com/Ericsson/eiffel-intelligence/wiki/Rules)>  

Body (application/json)  
<[Eiffel Event](https://github.com/eiffel-community/eiffel)>

Examples of this endpoint using curl  

    curl -X POST -H "Content-type:application/json" --data @EiffelArtifactCreatedEvent.json http://localhost:8090/rules/rule-check?rule=%7Bid%3Ameta.id%2Ctype%3Ameta.type%2Ctime%3Ameta.time%2Cgav%3Adata.gav%2CfileInformation%3Adata.fileInformation%2CbuildCommand%3Adata.buildCommand%7D

## Test a list of Rules on given list of objects  

    POST /rules/rule-check/aggregation

Body (application/json)  
 
    {  
       "listEventsJson": <Eiffel Events>,  
       "listRulesJson":  <Rules>  
    }  

Examples of this endpoint using curl  

    curl -X POST -H "Content-type: application/json"  --data @body.json  http://localhost:8090/rules/rule-check/aggregation
