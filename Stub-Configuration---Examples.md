# Intro Example
Examples below are fictive examples, don't expect that they works as they are. Some of them requires further external classes, further external (template) files. Also, to increase readability, the stub-config parent element is not mentioned. 
Examples below just for getting a little insight on how to configure the stub part. On the other hand this example should work:

```
<?xml version="1.0" encoding="UTF-8"?>
<wilma-stub xmlns="http://epam.github.io/Wilma/xsd/StubConfig" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://epam.github.io/Wilma/xsd/StubConfig http://epam.github.io/Wilma/xsd/StubConfig.xsd" groupname="test">
    <dialog-descriptor name="error-pattern-descriptor1" usage="always" comment="random comment">
      <condition-descriptor>
        <condition class="AlwaysFalseChecker" />
      </condition-descriptor>
      <response-descriptor code="502" delay="0" mimetype="text/plain" template="errorResponse1" />
  </dialog-descriptor>

  <template-descriptor name="template-descriptor_11">
    <template name="errorResponse1" type="text" resource="Bad Gateway" />
  </template-descriptor>
</wilma-stub>
```
Meanwhile this simple example can be loaded into Wilma, as you see, the condition will never match, so no stub response will be generated ever. Please note that if you change the condition class from `AlwaysFalseChecker` to `AlwaysTrueChecker`, for every request you will get the defined Bad Gateway response message.

Note: The following snipplet is always part of the stub xml config, however it is not presented, to increase readability:
```
<?xml version="1.0" encoding="UTF-8"?>
<wilma-stub xmlns="http://epam.github.io/Wilma/xsd/StubConfig" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://epam.github.io/Wilma/xsd/StubConfig http://epam.github.io/Wilma/xsd/StubConfig.xsd" groupname="test">

  <!-- PUT EXAMPLES BELOW INTO THIS PLACE -->

</wilma-stub>
```

# Example 1: Generating E500
```
<dialog-descriptor comment="CheckBalance - Error 500" name="check-balance-error-500" usage="always">
   <condition-descriptor>
       <condition class="JsonPathChecker">
           <param name="jsonPath" value="$.attributes.card_number"/>
           <param name="expected" value="0000000000000500"/>
       </condition>
   </condition-descriptor>
   <response-descriptor code="500" delay="0" mimetype="application/json" template="general-error">
       <template-formatter class="JsonTemplateFormatter"/>
   </response-descriptor>
</dialog-descriptor>
<template-descriptor name="template-descriptor_1">
   <template name="general-error" resource="error_general.json" type="xmlfile"/>
</template-descriptor>
```
Note: error_general.json file should be available as well.

# Example 2: Generating an XML response
```
<dialog-descriptor name="my-dialog-descriptor" usage="always">
   <condition-descriptor>
      <and>
         <condition class="CustomXQueryBodyChecker">
            <param name="xquery" value="(count(//*[local-name()='RequestName' and namespace-uri()='urn:a:complex:message:defn:v3'][1])=1)"/>
         </condition>
         <condition class="CustomXQueryBodyChecker">
            <param name="xquery" value="(//*[local-name()='AnID']=23987)"/>
         </condition>
      </and>
   </condition-descriptor>
   <response-descriptor code="200" delay="0" mimetype="text/xml" template="template_of_response">
      <template-formatter-set-invoker name="invoke_response_formatter"/>
   </response-descriptor>
</dialog-descriptor>
<template-descriptor name="response-template-descriptor">
   <template name="template_of_response" resource="response.xml" type="xmlfile"/>
   <template-formatter-set name="invoke_response_formatter">
      <template-formatter class="XslBasedTemplateFormatter">
         <param name="xslFile" value="response-formatter.xsl"/>
      </template-formatter>
   </template-formatter-set>
</template-descriptor>
```
In the above example, when both 2 conditions are met in the request, Wilma will load _response.xml_ as template, and will be sent back as response, after formatted by `XslBasedTemplateFormatter `class, using the _response-formatter.xsl_