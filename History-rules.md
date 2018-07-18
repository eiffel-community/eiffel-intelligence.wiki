**History Rules** below are used if you need to aggregate data from existing events linked upstream by received event.  An API to **ER (Event Repository)** that returns the historical events in right format must be configured in application.properties.

**HistoryExtractionRules** - JSON object of JMESPath identifier(s) which will create or modify the existing data in aggregated object for internal composition, same as "ExtractionRules".

**HistoryPathRules** - JMESPath identifier of the place where to insert the JSON object from "HistoryExtractionRules" in aggregated object, same as "MergeResolverRules" but it is relative to its position in the tree path returned from ER. The path for merging history data will get as long as the deep in the tree where your historical event exists.

A step by step example will be presented using [artifact aggregation rules](https://github.com/Ericsson/eiffel-intelligence/blob/master/src/main/resources/ArtifactRules_new.json).

Assume that an EiffelArtifactCreatedEvent is received and the upstream response tree looks like [this](https://github.com/Ericsson/eiffel-intelligence/blob/master/src/test/resources/upStreamResultFile.json).

The first event to be traversed in the tree is an EiffelCompositionDefinedEvent


  