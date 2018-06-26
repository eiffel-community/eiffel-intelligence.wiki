# Rules in Eiffel Intelligence

## Introduction
Eiffel Intelligence uses JMESPath for extracting informations from events and for post processing of data in an aggregated object.

JMESPath is a query language for JSON. You can extract and transform elements from a JSON document. The result of applying a JMESPath expression against a JSON document will always result in valid JSON, provided there are no errors during the evaluation process. This also means that, with the exception of JMESPath expression types, JMESPath only supports the same types support by JSON:

    number (integers and double-precision floating-point format in JSON)
    string
    boolean (true or false)
    array (an ordered, sequence of values)
    object (an unordered collection of key value pairs)
    null

Let's go to an example of simple query called identifier. An identifier is the most basic expression and can be used to extract a single element from a JSON object. The return value for an identifier is the value associated with the identifier. If the identifier does not exist in the JSON document, than a null value is returned. Assume that we have such JSON object {"a": {"b": {"c": {"d": "value"}}}} and we need to get the string "value" from object. The JMESPath identifier will be a.b.c.d. [JMESPath identifier documentation](http://jmespath.org/specification.html#identifiers).

Lets do some more complicated example on Eiffel event where we need to extract the "SUCCESS" from the event. The identifier for such JSON query will be data.value