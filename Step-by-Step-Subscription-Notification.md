Whenever an aggregated object is created or modified, it is evaluated against all registered subscriptions to find out whether it meets any subscription requirements. If it fulfils a subscription requirement then notification is sent to the subscriber as specified in that subscription. For further explanation, consider the following example:
Suppose a subscription is created (as shown below) by a user and then that is stored in the subscription database.
More detail about subscription and its fields can be found [here](https://github.com/eiffel-community/eiffel-intelligence/wiki/Subscription-API) and [here](https://github.com/eiffel-community/eiffel-intelligence-frontend/wiki/Add-Subscription).

    {
	"created": "2017-07-26",
	"notificationMeta": "http://127.0.0.1:3000/ei/test_subscription_rest",
	"notificationType": "REST_POST",
	"restPostBodyMediaType": "application/x-www-form-urlencoded",
	"notificationMessageKeyValues": [{
		"formkey": "e",
		"formvalue": "{parameter: [{ name: 'jsonparams', value : to_string(@) }, { name: 'runpipeline', value : 'mybuildstep' }]}"
	}],
	"repeat": false,
	"requirements": [{
			"conditions": [{
					"jmespath": "gav.groupId=='com.mycompany.myproduct'"
				},
				{
					"jmespath": "testCaseExecutions[?testCase.conclusion == 'SUCCESSFUL' && testCase.id=='TC5']"
				}
			],
			"type": "ARTIFACT_1"
		},
		{
			"conditions": [{
					"jmespath": "gav.groupId=='com.mycompany.myproduct'"
				},
				{
					"jmespath": "testCaseExecutions[?testCaseStartedEventId == '13af4a14-f951-4346-a1ba-624c79f10e98']"
				}
			],
			"type": "ARTIFACT_1"
		}
	],
	"subscriptionName": "Subscription_Test",
	"userName": "ABC" }

In this subscription, two requirements are given, where each requirement in turn contains two conditions. As per subscription logic, when all the conditions in any one of the given requirements are met in an aggregated object then the subscription is triggered. Triggering means that the subscriber will be notified with the chosen notification method. It should be noted that conditions are given as JMESPath rule. Let us suppose that an aggregated object, as shown in below, is created:
 
    {
	"created": "2017-07-26",
	"notificationMeta": "http://127.0.0.1:3000/ei/test_subscription_rest",
	"notificationType": "REST_POST",
	"restPostBodyMediaType": "application/x-www-form-urlencoded",
	"notificationMessageKeyValues": [{
		"formkey": "e",
		"formvalue": "{parameter: [{ name: 'jsonparams', value : to_string(@) }, { name: 'runpipeline', value : 'mybuildstep' }]}"
	}],
	"repeat": false,
	"requirements": [{
			"conditions": [{
					"jmespath": "gav.groupId=='com.mycompany.myproduct'"
				},
				{
					"jmespath": "testCaseExecutions[?testCase.conclusion == 'SUCCESSFUL' && testCase.id=='TC5']"
				}
			],
			"type": "ARTIFACT_1"
		},
		{
			"conditions": [{
					"jmespath": "gav.groupId=='com.mycompany.myproduct'"
				},
				{
					"jmespath": "testCaseExecutions[?testCaseStartedEventId == '13af4a14-f951-4346-a1ba-624c79f10e98']"
				}
			],
			"type": "ARTIFACT_1"
		}
	],
	"subscriptionName": "Subscription_Test",
	"userName": "ABC"
   }
