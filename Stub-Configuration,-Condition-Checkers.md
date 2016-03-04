## General checkers
The general checkers can be used for every request type, because they investigate the request headers and the request body as string.

  **If a general checker is called without parameter then it will return with false!**

#### OrPatternChecker
The `OrPatternChecker.class` searches for patterns in the request. If one of the pattern is an empty string, it returns false. Otherwise if one of the given patterns is found either in the headers or in the body or in the request URL, it returns true.
```
<condition class="OrPatternChecker">
	<param name="pattern1" value="WILMA-ERESPONSE500" />
	<param name="pattern2" value="ERROR-RESPONSE-NECESSARY_WWW_XXX" />
	...
</condition>
```
#### AndPatternChecker
The `AndPatternChecker.class` searches for patterns in the request. If one of the pattern is an empty string, it returns false. Otherwise if all of the given patterns are found either in the headers or in the body or in the request URL, it returns true.
```
<condition class="AndPatternChecker">
	<param name="pattern1" value="WILMA-ERESPONSE500" />
	<param name="pattern2" value="ERROR-RESPONSE-NECESSARY_WWW_XXX" />
	...
</condition>
```
#### AndRegExpChecker
The `AndRegExpChecker.class`processes the request's headers and the request's body. The parameter "value" attribute should be the desired regular expression and a header's value or one of the body's sub-strings must match with the expression to return with true. It is configurable with more parameters as the following picture presents and **to return with true all of the given regular expressions must be matched**. The "name" attribute is not taken into consideration.
```
<condition class="AndRegExpChecker">
	<param name="ex1" value="A[a-zA-Z]{8}ary" />
	<param name="ex2" value="Av[a-zA-Z]{7}ary" />
	...
</condition>
```
#### OrRegExpChecker
The `OrRegExpChecker.class` processes the request's headers and the request's body. The parameter "value" attribute should be the desired regular expression and a header's value or one of the body's sub-strings must match with the expression to return with true. It is configurable with more parameters as the following picture presents and **to return with true one of the given regular expressions must be matched**. The "name" attribute is not taken into consideration.
```
<condition class="OrRegExpChecker">
	<param name="ex1" value="A[a-zA-Z]{8}ary" />
	<param name="ex2" value="Av[a-zA-Z]{7}ary" />
	...
</condition>
```
## Method checkers
These condition checker classes can be used if the request method is the expected one or not. The follwing methods can be checked:
```
GET     ->  <condition class="GetMethodChecker" />
POST    ->  <condition class="PostMethodChecker" />
PUT     ->  <condition class="PutMethodChecker" />
DELETE  ->  <condition class="DeleteMethodChecker" />
HEAD    ->  <condition class="HeadMethodChecker" />
OPTIONS ->  <condition class="OptionsMethodChecker" />
```
In case you need combinations, like both GET and POST is ok, then use the
```
<or>
    <condition class="GetMethodChecker" />
    <condition class="PostMethodChecker" />
</or>
```
approach.  

Note: These condition checker classes are available since V1.5.x, before that, it can be used as external condition checker classes.

## Header checkers
#### Header parameter checker
This condition checker class provides the possibility to check if a request header exactly matches the given value. The `HeaderParameterChecker.class` can be configured with more than one parameter as the following xml snipplet presents. In the parameter the name attribute should be the header key/name and the value attribute should be the desired header value.
```
<condition class="HeaderParameterChecker">
    <param name="Content-Type" value="application/fastinfoset" />
    <param name="Wilma-Logger-ID" value="20131009092413.0000" />
	...
</condition>
```
#### AndHeaderPatternChecker
The `AndHeaderPatternChecker.class` checks all headers in the request and all of the parameters must be contained by the headers otherwise it returns with false. The parameter value attribute should be the desired value which can be contained by a header's value, so the name attribute is not taken into consideration. It is configurable with more parameters as the following picture presents.
```
<condition class="AndHeaderPatternChecker">
	<param name="wilmaSequence" value="example=dialog-descriptor-1" />
	<param name="wilmaSequence" value="example=dialog-descriptor-2" />
	...
</condition>
```
#### OrHeaderPatternChecker
The `OrHeaderPatternChecker.class` checks all headers in the request and if any of them contains any of the given parameter, returns true. The parameter value attribute should be the desired value which can be contained by a header's value, so the name attribute is not taken into consideration. It is configurable with more parameters as the following picture presents.
```
<condition class="OrHeaderPatternChecker">
	<param name="wilmaSequence" value="example=dialog-descriptor-1" />
	<param name="wilmaSequence" value="example=dialog-descriptor-2" />
	...
</condition>
```
#### AndHeaderRegExpChecker

The `AndHeaderRegExpChecker.class` checks all headers in the request. The parameter "value" attribute should be the desired regular expression and a header's value must match with the expression to return with true. It is configurable with more parameters as the following picture presents and **to return with true all of the given regular expressions must be matched**. The "name" attribute is not taken into consideration.
```
<condition class="AndHeaderRegExpChecker">
	<param name="ex1" value="A[a-zA-Z]{8}ary" />
	<param name="ex2" value="Av[a-zA-Z]{7}ary" />
	...
</condition>
```
#### OrHeaderRegExpChecker
The `OrHeaderRegExpChecker.class` checks all headers in the request. The parameter "value" attribute should be the desired regular expression and a header's value must match with the expression to return with true. It is configurable with more parameters as the following picture presents and **to return with true one of the given regular expressions must be matched**. The "name" attribute is not taken into consideration.
```
<condition class="OrHeaderRegExpChecker">
	<param name="ex1" value="A[a-zA-Z]{8}ary" />
	<param name="ex2" value="Av[a-zA-Z]{7}ary" />
	...
</condition>
```
## Body checkers
#### AndBodyPatternChecker
The `AndBodyPatternChecker.class` checks the message body as plain text and returns true if the message body contains all the values, which given in the parameters 'value' attribute. The 'name' attribute is not taken into consideration.
```
<condition class="AndBodyPatternChecker">
	<param name="errorPattern" value="WILMA-ERESPONSE500" />
	<param name="specialExpression" value="ALMAFA_ALMAFA" />
	...
</condition>
```
#### OrBodyPatternChecker
The `OrBodyPatternChecker.class` checks the message body as plain text and returns true if the message body contains any of the values, which given in the parameters 'value' attribute. The 'name' attribute is not taken into consideration.
```
<condition class="OrBodyPatternChecker">
	<param name="errorPattern" value="WILMA-ERESPONSE500" />
	<param name="specialExpression" value="ALMAFA_ALMAFA" />
	...
</condition>
```
#### AndBodyRegExpChecker
The `AndBodyRegExpChecker.class` processes the request's body. The parameter "value" attribute should be the desired regular expression and one of the body's sub-strings must match with the expression to return with true. It is configurable with more parameters as the following picture presents and **to return with true all of the given regular expressions must be matched**. The "name" attribute is not taken into consideration.
```
<condition class="AndBodyRegExpChecker">
	<param name="ex1" value="A[a-zA-Z]{8}ary" />
	<param name="ex2" value="Av[a-zA-Z]{7}ary" />
	...
</condition>
```
#### OrBodyRegExpChecker
The `OrBodyRegExpChecker.class` processes the request's body. The parameter "value" attribute should be the desired regular expression and one of the body's sub-strings must match with the expression to return with true. It is configurable with more parameters as the following picture presents and **to return with true one of the given regular expressions must be matched**. The "name" attribute is not taken into consideration.
```
<condition class="OrBodyRegExpChecker">
	<param name="ex1" value="A[a-zA-Z]{8}ary" />
	<param name="ex2" value="Av[a-zA-Z]{7}ary" />
	...
</condition>
```
## Url pattern checkers
#### AndUrlPatternChecker
The `AndUrlPatternChecker.class` checks the request's URL and all of the configured condition parameter's value must be contained by the URL otherwise it returns with false. The parameter's value attribute should be the desired value which can be contained by the URL, so the name attribute is not taken into consideration. It is configurable with more parameters as the following picture presents.
```
<condition class="AndUrlPatternChecker">
	<param name="param1" value="getParam1=example1" />
	<param name="param2" value="getParam1=example1" />
	...
</condition>
```
#### OrUrlPatternChecker
The `OrUrlPatternChecker.class` checks the request's URL and one of the configured condition parameter's value must be contained by the URL otherwise it returns with false. The parameter's value attribute should be the desired value, which can be contained by the URL, so the name attribute is not taken into consideration. It is configurable with more parameters as the following picture presents.
```
<condition class="OrUrlPatternChecker">
	<param name="param1" value="getParam1=example1" />
	<param name="param2" value="getParam1=example1" />
	...
</condition>
```
## Xml based checkers
There are 4 different built-in condition checkers for the easiest usage, when xml files arrive as the request body.

  **All of them must be configured with exactly one parameter!**

#### Xml message type checker
The `XmlMessageTypeChecker.class` searches for a node that's name is specified in the parameter 'value' attribute. **If the tag is declared with a prefix, the prefix must be provided as well**, like below:
```
<condition class="XmlMessageTypeChecker">
	<param name="some-element" value="xxx:getData" />
</condition>
```
#### Xml node value checker
The `XmlNodeValueChecker.class` searches for a node which has the specified name and value. **If the tag is declared with a prefix, the prefix must be provided as well**, like below:
```
<condition class="XmlNodeValueChecker">
	<param name="xxx:SomeID" value="179" />
</condition>
```
#### Xml attribute checker
The `XmlAttributeChecker.class` searches for a node which has the specified name, attribute and attribute's value. The attribute's name must be specified using XQuery syntax, like on the following picture. **If the tag is declared with a prefix, it must be provided as well!**
```
<condition class="XmlAttributeChecker">
	<param name="xxx:SomeID/@valid" value="true" />
</condition>
```
#### Custom XQuery checker
The `CustomXQueryBodyChecker.class` executes the given query on the request's body and transform the query result to a logical value. If the query result can not be transformed to a logical value, it will return with true.
The given query is validated syntactically when the stub configuration is parsed, if the query is syntactically invalid the entire stub configuration will be rejected.
```
<condition class="CustomXQueryBodyChecker">
	<param name="xquery" value="(//*[name()='xx:AlmaId'])='179'" />
</condition>
```
## JSON based checkers
There are 2 different built-in condition checkers for the easiest usage, when json files arrive as the request body.  **All of them must be configured with exactly two parameter!**
### JsonPath Checker
The `JsonPathChecker.class` runs the given JSONPath query and check whether the expected value is equal to the result if it is the checker will catch the request.
```
<condition class="JsonPathChecker">
    <param name="jsonPath" value="$.any_request[0].node_id"/>
    <param name="expected" value="94375490"/>
 </condition>
```
#### JsonPath RegEx Checker
The `JsonPathRegExChecker.class` runs the given JSONPath query and check whether the expected regexp matches to the result.
```
<condition class="JsonPathRegExChecker">
    <param name="jsonPath" value="$.any_request[0].message"/>
    <param name="expected" value=".*Error"/>
 </condition>
```
See more about the used library here: [https://code.google.com/p/json-path/](https://code.google.com/p/json-path/).
## Session Related Checkers
#### SessionIdChecker
The `SessionIdChecker` class checks if the request contains a header with the given _name_. The _value_ part of the parameter isn't used.
```
<condition class="SessionIdChecker">
    <param name="SESSION-ID" value="something"/>
</condition>
```
## Other Checkers
#### Always True/False Checkers
The `AlwaysTrueChecker` and the `AlwaysFalseChecker` built in condition classes - as their name suggest - will return with true/false result, always. Can be used for testing purposes, and when a request condition part should always be evaluated as true (or false).
