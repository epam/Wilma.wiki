### WARNING - THIS PAGE IS UNDER CONSTRUCTION IN ORDER TO PREPARE A NEW RELEASE OF WILMA (v2.x)
When Wilma is upgraded to version 2.x, a major change has happened in its configuration. The XML based configuration has been replaced with JSON based configuration. In case you use the old (version <2.x) Wilma version, please use [this reference page](https://github.com/epam/Wilma/wiki/Stub-Configuration,-Template-Formatters---old-version).

## Response Formatters
Wilma offers the possibility of using both internal and external response formatters. In the following sections the built-in (therefore internal) formatter classes are explained, and at the end of the page, you will find info about the external response formatters.

## XSL based XML response formatter
`XslBasedResponseFormatter.class` creates an XML response based on an XSL file and template XML using the request body. The template XML file should be configured as a template and the XSL file as parameter of the template formatter element in the stub configuration.
  **The XSL file name always has to be defined as a response formatter param in the stub configuration!**
```
            "responseFormatter": {
              "class": "XslBasedResponseFormatter",
              "parameters": [ { "name": "xslFile", "value": "exampleBase.xsl" } ]
            }
```
The formatter dynamically sets the request body as a parameter into the XSL file (**with name** `"request"`
  **)**, so every information can be selected from the request by an XPath expression. **The XSL must be stored in the 'templates' folder!**

Example usage of the dynamically set request XML:
```
<?xml version="1.0"?>
<xsl:stylesheet xmlns:xsl="http://www.w3.org/1999/XSL/Transform" xmlns:xs="http://www.w3.org/2001/XMLSchema" xmlns:fn="http://www.w3.org/2005/xpath-functions" 
xmlns:xxx="urn:example:elements:v4" version="2.0">
	<xsl:output method="xml" indent="yes" encoding="UTF-8"/>
	<!-- define the parameter that is set dynamically by the XslBasedTemplateFormatter -->
        <xsl:param name="request" />
	<!-- sample select from the request with XPath -->
	<xsl:param name="sampleID" select="$request//xxx:SampleID"/>
```
## String based response formatters
#### StringReplaceResponseFormatter
`StringReplaceResponseFormatter.class` replaces all occurrences of a string in the response template with another string. Multiple parameters are allowed.
```
            "responseFormatter": {
              "class": "StringReplaceTemplateFormatter",
              "parameters": [ { "name": "a", "value": "ALMAFA" },
                              { "name": "this", "value": "HELLO" } ]
            }
```
Using this response formatter, if the template is 'this is a template' text, after applying the formatter, the result will be: 'HELLO is ALMAFA templALMAFAte'.

#### StringRegexpReplaceResponseFormatter
`StringRegexpReplaceResponseFormatter.class` replaces all occurrences of a regular expression with another string. If the regular expression has an invalid syntax, the response formatter will throw an exception. Multiple parameters are allowed.
```
            "responseFormatter": {
              "class": "StringRegexpReplaceResponseFormatter",
              "parameters": [ { "name": "[0-2]+", "value": "HELLOBELLO" },
                              { "name": "a", "value": "ALMAFA" } ]
            }
```
Using this response formatter, if the template is '123 this is a template 123' text, after applying the formatter, the result will be: 'HELLOBELLO3 this is ALMAFA templALMAFAte HELLOBELLO3'.

## JSON based response formatters
#### JsonResponseFormatter
`JsonResponseFormatter.class` will read and parse the given template JSON file and generates a response using the JSON path expressions in the template.
```
        "responseDescriptor": {
          "code": 200,
          "delay": 0,
          "mimeType": "application/json",
          "templateName": "json_answer",
          "responseFormatterSet": [
            {
            "responseFormatter": { "class": "JsonResponseFormatter" }
          ]
        }

```
The template file must be given as a template at the `"templates"` array of the stub configuration:
```
"templates": [
      {
        "name": "json_answer",
        "type": "jsonFile",
        "resource": "template.json"
      }
   ]
```
Every JSON Path expression in the JSON tree will be evaluated and replaced with the result from the JSON request.

Example for an incoming request:
```
{
   "characters":[
      {
         "name":"Jaime Lannister",
         "title":"The Kingslayer",
         "location":"King's Landing"
      },
      {
         "name":"Arya Stark",
         "title":"Cat of the Canals",
         "location":"Unknown"
      }
   ],
   "story":"Song of Ice and Fire"
}
```
Template json (this files should be uploaded to Wilma and initialized as a template): 
```
{
   "yourFavorites":{
      "theFavorite":"$.characters[0].name",
      "secondFavorite":"$.characters[1].name"
   }
}
```
Generated response:
```
{
   "yourFavorites":{
      "theFavorite":"Jaime Lannister",
      "secondFavorite":"Arya Stark"
   }
}
```
## Sequence based response formatters
#### SequenceAwareXslBasedResponseFormatter
The first parameter has to be the XSL file the rest are optional parameters, provides the functionality of `XslBasedResponseFormatter` for sequences.
```
"responseFormatter": {
    "class": "SequenceAwareXslBasedResponseFormatter",
    "parameters": [ { "name": "xslFile", "value": "Example_Response_Base.xsl" },
                    { "name": "type:Google", "value": "url:www.google.com" } ]
    }
```
#### SequenceAwareJsonResponseFormatter
Provides the functionality of JsonResponseFormatter for sequences.
For further information about their use check [Sequence Handling](https://github.com/epam/Wilma/wiki/Sequence-Handling).

#### SOAP messages
HTTP messages which follow the rules of SOAP protocol need no configuration at all. Every SOAP request and response will be identified with the soap name of the message.
#### REST messages
HTTP messages uses RESTful services has no information inside them which makes possible to determine the name of the message.
To solve this problem we can pass rules as parameters to the response formatter. (Example in **Response generation** section: `<param name="type:Important" value="url:.*/PancakeLand" />`

  **Concrete name and url:** This example shows us how to add a name url pair for a RESTful service. With this config all request-response which is XML or JSON will be identified in the current sequence with name _GoogleRequest_ and _GoogleResponse_ if the request was posted to [www.google.com](http://www.google.com).
```
{ "name": "type:Google", "value": "url:www.google.com" }
```
  **Url expression:** This example shows how to add a name url pair for a RESTful service which can have multiple endpoint. With this config all request-response which is XML or JSON will be identified in the current sequence with name _MultiEndPointRequest_ and _MultiEndpointResponse_ if the request was posted to a URL which matches to the java regular expression (_*.com:1234/endpoint_service_).
```
{ "name": "type:MultiEndPoint", "value": "url:.*.com:1234/endpoint_service" }
```
  **Type query:** Sometimes the same URL can handle multiple XML message type, in this case we can have multiple message sent to the same URL. To separate the different kind of messages we can define a type query associated with the URL. It means that when a request goes to the target URL the actual request name will be the result of the XPATH expression passed after `typequery:` key word.
```
{ "name": "typequery:local-name(/*)", "value": "url:company.com/xml_service" }
```
**WARNING:** the value after url key word must be a valid java regular expression. If you want to use regexp characters in the actual value you have to escape it.

NOTE: when multiple messages have the same identifier only the latest version of the message can be identified in the sequence. So having two SampleRequest only the second one will be available.

#### XSL transformation
`SequenceAwareXslBasedResponseFormatter`: All message in the sequence can be accessed from the XSL file which performs the transformation like this:
```
<xsl:param name="request" />
<xsl:param name="AuthenticationRequest" />
<xsl:param name="currency" select="$AuthenticationRequest//ns5:UserToken" /> 
<xsl:param name="UserName" select="$request//ns5:UserName" />
```

#### JSON PATH transformation
`SequenceAwareJsonResponseFormatter`: Unlike XSL transformation JSON used the template itself to define the transformation rules, that's the same as the non-sequence-aware JSON formatter. However in the template we can refer the previous messages with their name by putting it after the $ mark.
```
{
   "id" : "$.user_data.id",
   "same_id_but_different_reference" : "$request.user_data.id",
   "previous_data" : "$PreviouseRequest.content.user.previous_data"
}
```

## Header manipulation
You may set response headers by using the built in `HeaderFormatter` class (since V1.5), where the parameter name is used as name of the header, and value is used as value of the header, like:

```
"responseFormatter": {
    "class": "HeaderFormatter",
    "parameters": [ { "name": "myHeaderName", "value": "myHeaderValue" },
                    { "name": "anotherHeaderName", "value": "anotherHeaderValue" } ]
    }
```

## External Response Formatters
By implementing the `com.epam.wilma.domain.stubconfig.dialog.response.ResponseFormatter` interface, it is possible to create your own/custom response formatter. The interface has one method to be implemented, that is the following:
```
    /**
     * Formats a response with the given parameters.
     *
     * @param wilmaRequest     is a specific object, which contains the request headers and the uncompressed request body.
     * @param resp             is the HttpServletResponse itself, offering the possibility of setting response attributes directly
     * @param responseResource is the specified response which will be modified by the formatter
     * @param parameters       is the necessary parameters of the response formatter class
     * @return with the formatted response resource
     * @throws Exception if error occurs, it will be caught by the stub mechanism
     */
    byte[] formatResponse(WilmaHttpRequest wilmaRequest, final HttpServletResponse resp,
                          byte[] responseResource, final ParameterList parameters) throws Exception;

```
If you implement it, and upload it as response-formatter class (or jar), you may use your response-formatter class in stubConfig.json files.
