### WARNING - THIS PAGE IS UNDER CONSTRUCTION IN ORDER TO PREPARE A NEW RELEASE OF WILMA (v2.x)
When Wilma is upgraded to version 2.x, a major change has happened in its configuration. The XML based configuration has been replaced with JSON based configuration. In case you use the old (version <2.x) Wilma version, please use [this reference page](https://github.com/epam/Wilma/wiki/Stub-Configuration,-XML-based).

### Introduction to JSON Based Stub Configuration
The most important part of the Stub part is its configuration. When the approach is designed some key points were considered:
- It must be usable for any kind of SW development project that needs a stub solution. Therefore it must be independent from the projects.
- It must be flexible enough to be extended by testers/developers if project specific things should be added.
- It must be easy to implement and use
- It must be easy to change the configuration on the fly (during run-time), even for temporary configs.

A JSON based approach was selected, the (JSON schema file is available here)[https://github.com/epam/Wilma/blob/master/wilma-application/modules/wilma-stub-configuration-parser/src/main/resources/StubConfig.json].
 
***
Main objects: **wilmaStubConfiguration, dialogDescriptors and templates**
```
{
  "wilmaStubConfiguration": {
    "dialogDescriptors": [
      {
        "groupName": ...,
        "usage": ...,
        "comment": ....,
        "conditionDescriptor": ...,
        "responseDescriptor": ...
      }
    ],
    "templates": [
      {
        "name": ...,
        "type": ...,
        "resource": ...
      }
    ]
  }
}
```

***
Object: **dialogDescriptors**

The stub configuration contains an array of **dialogDescriptors** that describes one or more request-response pair(s) - with what response the stub should answer in case of a specific request. 

Its **groupName** is mandatory, should be meaningful and unique.
Definition:
```
 "groupName": {
          "description": "The name of the Stub Configuration, if it is missing, the name will be considered as: 'Default'",
          "type": "string",
          "minLength": 1,
          "maxLength": 128,
          "default": "Default"
        }
```
 
**usage** is optional, default value: always, 
   - "always" means this dialog descriptor is valid when Wilma is running. 
   - "timeout" means that when the specific dialogDescriptor object appears, after a timeout (specified in minutes in **validityValue**), the dialogDescriptor will be disabled 
   - "hitCount" means that after this dialogDescriptor has been applied for N times (defined in **validityValue**), the dialogDescriptor will be disabled
   - "disabled" means that this dialogDescriptor is not in use

Definition:
```
"usage": {
            "type": "string",
            "enum": [
              "always",
              "timeout",
              "hitCount",
              "disabled"
            ],
            "default": "always"
}
```
The **comment** object is optional, may be used to describe the purpose of the dialogDescriptor (like: "This req-resp pair is to test bad response from X service, when xxx attribute is missing, however should not.")  
Definition:
```
    "commentDefinition": {
      "description": "Object that hold an optional comment text",
      "type": "string",
      "minLength": 1,
      "maxLength": 1024
    }
```

On-the-fly behavior: dialogDescriptors can be added / removed on-the-fly by using Wilma admin pages. When an object become disabled and that object was not originally in the starting Wilma-stub, the object itself should be deleted as well from the active structure.

The dialogDescriptor contains two more mandatory fields: a conditionDescriptor and a responseDescriptor object.

*** 
Object: **conditionDescriptor**

This object describes a complex condition which should be evaluated by the switch engine (= part of Wilma that decides between proxying the request or generating a stub response).
 
method: `ResponseDescriptor evaluateCondition(DialogDescriptor, RequestMessage)`, -> evaluates the ConditionDescriptor part and returns with the ResponseDescriptor class this condition matched, or NULL in case condition failed.
When has value -> Stub shall be activated with the ResponseDescriptor info.
When has no value (NULL) -> goes to next DialogDescriptor, or if no such left -> proxy mode is used

Its definition is the following:
```
"conditionDescriptorDefinition": {
      "description": "Describes a complex condition which should be evaluated by the switch engine",
      "type": "object",
      "oneOf": [
        {
          "$ref": "#/definitions/conditionDefinition"
        },
        {
          "$ref": "#/definitions/conditionSetInvokerDefinition"
        },
        {
          "$ref": "#/definitions/booleanConditionDefinition"
        }
      ]
    }
```
from where 
* `conditionDefinition` represents a single condition that should be evaluated, and its result is a boolean value.
* `conditionSetInvokerDefinition` represents a set of conditions, and
* `booleanConditionDefuinition` represents a ....
and a conditionDescriptor must contain exactly one of the objects above.

***
Object: **condition**
This object describes a single condition that should be evaluated, its result is a boolean value.

In real life it looks like:
```
"condition": {
            "class": ...,
            "negate": ...,
            "parameters": [
              {
                "name": ...,
                "value": ...
              }
            ]
          }
```
Where
* `"class"` is the used class that describes the type of the check. See details below and [Built-in condition checker classes](https://github.com/epam/Wilma/wiki/Stub-Configuration,-Condition-Checkers) page to get further information about built-in condition checkers usage.
* `"negate"`=false|true    - optional, if it is true then negates the final result of the condition, default=false
* `"parameters"` array is optional and should contain as many `"name"` / `"value"` pairs as expected by the specified class. The value of these objects are always strings. 

Notes on `"class"` object:
If the class is not a built-in one, then the class should be loaded dynamically and its checker method should be called. 

**Used interface**: `boolean conditionEvaluator(RequestMessage, negate, parameters[])`
In case a custom class is in use, it is loaded at the evaluation of the configuration JSON itself, not later. 

***
Object: **booleanCondition**

``booleanCondition`` can be: ``<and>[conditions]</and>``, ``<or>[conditions]</or>``, ``<not>[single condition]</not>``: logical OR or AND between its sub-element values or negate the result. Sub-elements can be boolean-condition(s) and/or conditions and/or condition-set-invokers.

``<condition-set-invoker name="nameofthespecificconditionset"/>`` just evaluates the given condition-set.
 
Pls note, that by referring to itself, an endless loop can be configured -> this is checked and forbidden by Wilma 

condition descriptor contains either 1 boolean-condition, or 1 condition, or 1 condition-set-invoker


***
Element: **response-descriptor**

This element describes what answer should be sent back, and in case a template is used, what method should be used to make it up-to-date.
```
<response-descriptor
      delay=N                 -   optional, default value is 0, delay of the response in seconds, 0 means no delay
      code=N                  - optional, response code, default value is 200 (here E500 and others can be specified)           
      mimetype=text/plain|text/html|text/xml|application/xml|application/soap+xml|application/json      - describes the response content type
      template=templeName   -  name of the template to be used for the answer
      > 
              0..N*: <template-formatter  class=templateFormatterClassName> 
                               0..N: <param name="xxxx" value="yyy" /> 
                     </template-formatter> 
              0..N*: <template-formatter-set-invoker name=nameofthespecificformatterset />           
/>
```

**template-formatters** and **template-formatter-set-invokers** are called in order, from top to bottom, class defines the method, can be external too, by calling `TemplateResource formatTemplate(RequestMessage, TemplateResource, Param[])` method 

template-formatters and template-formatter-set-invokers can be mixed, as necessary

**See [Template Formatters](https://github.com/epam/Wilma/wiki/Stub-Configuration,-Template-Formatters) page to get further information about template formatters usage.**
 
**param** is as many as necessary for the class to work on resource. The value of "Name" and "Value" attributes should be Strings, no further restriction is allowed. 

**template-formatter-set-invokers** just applies the specific template-formatter-set on the resource.

Pls note, that by referring to itself, an endless loop can be configured -> this is checked and forbidden by Wilma.

***
Element: **template-descriptor**

The **template-descriptor** part contains many template definitions, and methods how the actual template elements should be filled. The same physical response template can be used by several template-descriptors, as the same template - by using different fill methods - can be used for different purposes.

***
Element: **template**

This element describes a template file and how it should be handled when it is used as response.
```
<template
       name=UNIQUE_NAME_FOR_THIS_TEMPLATE 
       type=text|xmlfile|htmlfile|textfile|external
       resource=xxx />
```
**type** is the type of the resource. in case of text, it is embedded (resource contains the value), other case (*file) name of the file

in case of external, the resource should be a class name, that class should be loaded and its `String loadTemplateResource(name)` method (interface) will be called in order to generate the template.

Resource is always a String (meaning depends on the type).

***
Element: **template-formatter-set**

This element is used to collect a set of template formatters, in order to use them later on templates.
```
<template-formatter-set name=UNIQUENAMEOFTHEFORMATTERSET>
      0..N*: <template-formatter class=templateFormatterClassName> 
                          0..N: <param name="xxxx" value="yyy" /> 
             </template-formatter> 
      0..N*: <template-formatter-set-invoker name=nameofthespecificformatterset>
</template-formatter-set>
```        
See **Element: response-descriptor** for details on sub-elements
 
***
Element **condition-templates**

This element contains reusable condition sets those can be called in the condition-descriptor. Contains 1..N **condition-set**s.

Condition templates have unique names.

***
Element **condition-set**
This element contains reusable condition sets those can be called in the condition-descriptor.
```
<condition-set name="UNIQUE_NAME_OF_THE CONDITION_SET">
    1:  <boolean-condition> 
              2..N*: <condition ... />  |  <boolean-condition .../> |  <condition-set-invoker .../>
        </boolean-condition>
     |
    1:  <condition .../>
     |
    1:  <condition-set-invoker name=nameofthespecificconditionset /> 
</condition-set>
```
Note: The ONLY diff between condition-descriptor and condition-set is that condition-set has a unique name.

***
Validation: the configuration xml should be validated, not just formally, but logically too (like if a dialog-descriptor refers to a template, then there should be a template descriptor for it)

In case of validation error:
- at Wilma startup check: Wilma writes meaningful error message to console and exits
- at run-time: change requests are refused (with meaningful error message), and the original - validated - configuration remains in use 

***
**See [Example Stub configuration](https://github.com/epam/Wilma/wiki/Stub-Configuration,-Examples) page to get some real world usage possibilities.**
***
Among the main elements of configuration xml described here, further elements may exist in the xml file, like
- [Interceptors](https://github.com/epam/Wilma/wiki/Stub-Configuration,-Interceptors)
- [Sequences](https://github.com/epam/Wilma/wiki/Sequence-Handling) 
