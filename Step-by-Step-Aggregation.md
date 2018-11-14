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


