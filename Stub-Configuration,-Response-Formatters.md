### WARNING - THIS PAGE IS UNDER CONSTRUCTION IN ORDER TO PREPARE A NEW RELEASE OF WILMA (v2.x)
When Wilma is upgraded to version 2.x, a major change has happened in its configuration. The XML based configuration has been replaced with JSON based configuration. In case you use the old (version <2.x) Wilma version, please use [this reference page](https://github.com/epam/Wilma/wiki/Stub-Configuration,-Template-Formatters---old-version).

## Template Formatters
Wilma offers the possibilty of using both internal and external template formatters. In following sections, the built-in (internal) formatter classes are explained, and at the end of the page, you will find info about the external template formatters.

## XSL based XML template formatter
`XslBasedTemplateFormatter.class` creates an XML response based on an XSL file and template XML using the request body. The template XML file should be configured as a template and the XSL file as parameter of the template formatter element in the stub configuration.
  **The XSL file name always has to be defined as a template formatter param in the stub configuration!**
```
<template-formatter class="XslBasedTemplateFormatter">
	<param name="xslFile" value="Example_Response_Base.xsl" />
</template-formatter>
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
## String based template formatters
#### StringReplaceTemplateFormatter
`StringReplaceTemplateFormatter.class` replaces all occurences of a string in the response template with another string. Multiple parameters are allowed.
```
<template-formatter class="StringReplaceTemplateFormatter">       
        <param name="a" value="ALMAFA"/>
        <param name="this" value="HELLO"/>
</template-formatter>
```
Using this template formatter, if the template is 'this is a template' text, after applying the formatter, the result will be: 'HELLO is ALMAFA templALMAFAte'.

#### StringRegexpReplaceTemplateFormatter
`StringRegexpReplaceTemplateFormatter.class` replaces all occurrences of a regular expression with another string. If the regular expression has an invalid syntax, the template formatter will throw an exception. Multiple parameters are allowed.
```
<template-formatter class="StringRegexpReplaceTemplateFormatter">
        <param name="[0-2]+" value="HELLOBELLO"/>
        <param name="a" value="ALMAFA"/>
</template-formatter>
```
Using this template formatter, if the template is '123 this is a template 123' text, after applying the formatter, the result will be: 'HELLOBELLO3 this is ALMAFA templALMAFAte HELLOBELLO3'.

## JSON based template formatters
#### JsonTemplateFormatter
`JsonTemplateFormatter.class` will read and parse the given template JSON file and generates a response using the JSON path expressions in the template.
```
<response-descriptor code="200" delay="0" mimetype="application/json" template="json_answer">
    <template-formatter class="JsonTemplateFormatter" />
</response-descriptor>
```
The template file must be given as a template in the _template-descriptor_ section.
```
<template-descriptor name="json-template-descriptor">
    <template name="json_answer" resource="template.json" type="jsonfile"/>
</template-descriptor>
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
## Sequence based template formatters
#### SequenceAwareXslBasedTemplateFormatter
The first parameter has to be the XSL file the rest are optional parameters, provides the functionality of `XslBasedTemplateFormatter` for sequences.
```
<template-formatter class="SequenceAwareXslBasedTemplateFormatter">
	<param name="xslFile" value="Example_Response_Base.xsl" />
	<param name="type:Google" value="url:www.google.com"/>
</template-formatter>
```
#### SequenceAwareJsonTemplateFormatter
Provides the functionality of JsonTemplateFormatter for sequences.
For further information about their use check [Sequence Handling](https://github.com/epam/Wilma/wiki/Sequence-Handling).

#### SOAP messages
HTTP messages which follow the rules of SOAP protocol need no configuration at all. Every SOAP request and response will be identified with the soap name of the message.
#### REST messages
HTTP messages uses RESTful services has no information inside them which makes possible to determine the name of the message.
To solve this problem we can pass rules as parameters to the template formatter. (Example in **Response generation** section: `<param name="type:Important" value="url:.*/PancakeLand" />`

  **Concrete name and url:** This example shows us how to add a name url pair for a RESTful service. With this config all request-response which is XML or JSON will be identified in the current sequence with name _GoogleRequest_ and _GoogleResponse_ if the request was posted to [www.google.com](http://www.google.com).
```
<param name="type:Google" value="url:www.google.com"/>
```
  **Url expresson:** This example shows how to add a name url pair for a RESTful service which can have multiple endpoint. With this config all request-response which is XML or JSON will be identified in the current sequence with name _MultiEndPointRequest_ and _MultiEndpointResponse_ if the request was posted to a URL which matches to the java regular expression (_*.com:1234/endpoint_service_).
```
<param name="type:MultiEndPoint" value="url:.*.com:1234/endpoint_service"/>
```
  **Type query:** Sometimes the same URL can handle multiple XML message type, in this case we can have multiple message sent to the same URL. To separate the different kind of messages we can define a type query associated with the URL. It means that when a request goes to the target URL the actual request name will be the result of the XPATH expression passed after typequery: key word.
```
<param name="typequery:local-name(/*)" value="url:company.com/xml_service"/>
```
**WARNING:** the value after url key word must be a valid java regular expression. If you want to use regexp characters in the actual value you have to escape it.

NOTE: when multiple messages have the same identifier only the latest version of the message can be identified in the sequence. So having two SampleRequest only the second one will be available.

#### XSL transformation
`SequenceAwareXslBasedTemplateFormatter`: All message in the sequence can be accessed from the XSL file which performs the transformation like this:
```
<xsl:param name="request" />
<xsl:param name="AuthenticationRequest" />
<xsl:param name="currency" select="$AuthenticationRequest//ns5:UserToken" /> 
<xsl:param name="UserName" select="$request//ns5:UserName" />
```

#### JSON PATH transformation
`SequenceAwareJsonTemplateFormatter`: Unlike XSL transformation JSON used the template itself to define the transformation rules, that's the same as the non-sequence-aware JSON formatter. However in the template we can refer the previous messages with their name by putting it after the $ mark.
```
{
   "id" : "$.user_data.id",
   "same_id_but_different_reference" : "$request.user_data.id",
   "previous_data" : "$PreviouseRequest.content.user.previous_data"
}
```

## Header manipulation
You may set response headers by using the built in `HeaderFormatter` class (since V1.5), where the param name is used as name of the header, and value is used as value of the header, like:

```
<template-formatter class="HeaderFormatter">
	<param name="myHeaderName" value="myHeaderValue" />
	<param name="anotherHeaderName" value="anotherHeaderValue"/>
</template-formatter> 
```

## External Template Formatters
By implementing the `com.epam.wilma.domain.stubconfig.dialog.response.template.TemplateFormatter` interface, it is possible to create your own/custom template formatter. The interface has one method to be implemented, that is the following:
```
    /**
     * Formats a template with the given parameters.
     *
     * @param wilmaRequest     is a specific object, which contains the request headers and the uncompressed request body.
     * @param resp             is the HttpServletResponse itself, offering the possibility of setting response attributes directly
     * @param templateResource is the specified template which will be modified by the formatter
     * @param params           is the necessary parameters of the template formatter class
     * @return with the formatted template resource
     * @throws Exception if error occurs, it will be caught by the stub mechanism
     */
    byte[] formatTemplate(WilmaHttpRequest wilmaRequest, final HttpServletResponse resp,
                          byte[] templateResource, final ParameterList params) throws Exception;

```
If you implement it, and upload it as template-formatter class (or jar), you may use your template-formatter class in stubConfig.xml files.
