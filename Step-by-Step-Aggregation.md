Two main tasks of the Eiffel Intelligence(EI) are data aggregation and subscription notification. EI flow tests serve as a tool to understand the flow of EI to perform the above-mentioned tasks. Following, we go through a flow test step-by-step.
Suppose, we publish an “EiffelArtifactCreatedEvent” (given below) on the message bus. 

    {
	"meta": {
		"time": 1473177136433,
		"source": {
			"domainId": "example.domain"
		},
		"type": "EiffelArtifactCreatedEvent",
		"id": "ccce572c-c364-441e-abc9-b62fed080ca2",
		"version": "1.0.0"
	},
	"links": [{
			"target": "23df3bd2-c620-42ce-80ba-b7ba6551c9f9",
			"type": "COMPOSITION"
		},
		{
			"target": "9ace5eea-3547-45f6-be4d-25b43d87e6dc",
			"type": "ENVIRONMENT"
		},
		{
			"target": "51601fdb-db7c-4b3f-862e-da1154e4ae96",
			"type": "PREVIOUS_VERSION"
		},
		{
			"target": "51c77087-74e2-449f-9def-00acd5e2c944",
			"type": "CONTEXT"
		}
	],
	"data": {
		"customData": [{
				"value": "ArtC2",
				"key": "name"
			},
			{
				"value": 53,
				"key": "iteration"
			}
		],
		"fileInformation": [{
				"extension": "jar",
				"classifier": "debug"
			},
			{
				"extension": "",
				"classifier": "test"
			},
			{
				"extension": "exe",
				"classifier": ""
			}
		],
		"gav": {
			"version": "1.53.0",
			"artifactId": "sub-system",
			"groupId": "com.mycompany.myproduct"
		}
	}
    }


When this message is received at EI, processing begins for possible aggregation and notification. First step is to extract the message body from the incoming message/event.  In the next step rules object for the message is extracted. The rules object is a set of rules in JSON format that helps extract required information from an event by using JMESPath API (for more information about the EI rules follow this link). From the rules object, “IdentyfyRules” is extracted which is a JMESPath identifier of ids and will be used to search for all existing aggregated objects linked to the event under process. Here it should be noted that rules object path is configured in the application.properties file as “rules.path”.

**Rule object extracted from the event under consideration:**

    {
	"TemplateName": "ARTIFACT_1",
	"Type": "EiffelArtifactCreatedEvent",
	"TypeRule": "meta.type",
	"IdRule": "meta.id",
	"StartEvent": "YES",
	"IdentifyRules": "[meta.id]",
	"MatchIdRules": {
		"_id": "%IdentifyRules_objid%"
	},
	"ExtractionRules": "{ id : meta.id, type : meta.type, time : meta.time, gav : data.gav, fileInformation : data.fileInformation, buildCommand : data.buildCommand }",
	"DownstreamIdentifyRules": "links | [?type=='COMPOSITION'].target",
	"DownstreamMergeRules": "{\"externalComposition\":{\"eventId\":%IdentifyRules%}}",
	"DownstreamExtractionRules": "{artifacts: [{id : meta.id}]}",
	"HistoryIdentifyRules": "links | [?type=='COMPOSITION'].target",
	"HistoryExtractionRules": "{id : meta.id, gav : data.gav, fileInformation : data.fileInformation}",
	"HistoryPathRules": "{artifacts: [{id: meta.id}]}",
	"ProcessRules": null,
	"ProcessFunction": null
    }



