When the start event **ArtifactCreatedEvent** has been aggregated we assume that it has triggered a test case and an **EiffelTestCaseTriggeredEvent** is **_received_** that looks like below.

```javascript
{
   "data":{
      "customData":[
         {
            "key":"name",
            "value":"TCT7"
         },
         {
            "key":"iteration",
            "value":1
         }
      ],
      "testCase":{
         "id":"TC5",
         "uri":"https://other-tm.company.com/testCase/TC5",
         "tracker":"My Other Test Management System"
      }
   },
   "meta":{
      "type":"EiffelTestCaseTriggeredEvent",
      "source":{
         "domainId":"example.domain"
      },
      "version":"1.0.0",
      "id":"6d3df0e0-404d-46ee-ab4f-3118457148f4",
      "time":1490777327230
   },
   "links":[
      {
         "type":"CONTEXT",
         "target":"bebdb0b7-f59e-4b77-ba8e-3912593d0153"
      },
      {
         "type":"IUT",
         "target":"6acc3c87-75e0-4b6d-88f5-b1a5d4e62b43"
      }
   ]
}
```

The next step is to fetch the rules for this event and they are:

```javascript
{
    "TemplateName":"ARTIFACT_1",
    "Type":"EiffelTestCaseTriggeredEvent",
    "TypeRule": "meta.type",
    "IdRule": "meta.id",
    "StartEvent": "NO",
    "IdentifyRules" : "links | [?type=='IUT'].target",
    "MatchIdRules": {"_id": "%IdentifyRules_objid%"},
    "ExtractionRules" : "{ testCaseTriggeredEventId:meta.id, testCaseTriggeredTime:meta.time, outcome:data.testCase }",
    "MergeResolverRules": "[ {NONEPATH:NONE}, {testCaseExecutions: [{ testCaseTriggeredEventId: meta.id }]} ]",
    "ArrayOptions": "",
    "HistoryIdentifyRules": "",
    "HistoryExtractionRules": "",
    "ProcessRules":null,
    "ProcessFunction" : null
}
```

Having the rules we need to check if content from this event can be appended to an aggre
