## Message Sequence Handling
Wilma offers the possibility of not just generating stub response based on the request information, but allows collecting request-response pairs and use their content to generate a stub response - or use such information for any other purpose. 

Built-in classes used for Message Sequence Handling:

*   SessionIdBasedSequenceHandler
*   SessionIdChecker
*   SequenceAwareXslBasedTemplateFormatter
*   SequenceAwareJsonTemplateFormatter

To decide whether a request-response pair is part of our sequence is the responsibility of the `SequenceHandler`. There's a built-in version of `SequenceHandler` interface called `SessionIdBasedSequenceHandler`, however custom implementation can be used instead of this.

Example configuration:
```
<sequence-descriptor name="session-collector" class="SessionIdBasedSequenceHandler" >
        <condition-descriptor>
            <condition class="SessionIdChecker">
                <param name="SESSION-ID" value="something"/>
            </condition>
        </condition-descriptor>
        <sequence-class-parameters>
            <param name="headerName" value="SESSION-ID"/>
        </sequence-class-parameters>
</sequence-descriptor>
```
In the above config, the `SessionIdChecker` serves to filter out request which don't have a HTTP header called "SESSION-ID". `SessionIdBasedSequenceHandler` will group requests into sequences based on the value of the "SESSION-ID" header.

#### Response generation:
In order for the template formatter to receive the sequences that the stubbed request belongs to its response descriptor has to reference the name of the specific sequence descriptor. (In the example: `sequenceDescriptorName="session-collector"`):
```
<template-descriptor name="template-descriptor-MagicResponse">
        <template name="template_MagicResponse" type="xmlfile" resource="MagicResponse.xml"/>
        <template-formatter-set name="invoke_MagicResponse">
            <template-formatter class="SequenceAwareXslBasedTemplateFormatter">             
                <param name="xslFile" value="MagicResponse.xsl" />
                <param name="type:Important" value="url:.*/PancakeLand" />
            </template-formatter>
        </template-formatter-set>
</template-descriptor>
```
## Template formatters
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