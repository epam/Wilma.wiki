### WARNING - THIS PAGE IS UNDER CONSTRUCTION IN ORDER TO PREPARE A NEW RELEASE OF WILMA (v2.x)
When Wilma is upgraded to version 2.x, a major change has happened in its configuration. The XML based configuration has been replaced with JSON based configuration. In case you use the old (version <2.x) Wilma version, please use [this reference page](https://github.com/epam/Wilma/wiki/Stub-Configuration,-Interceptors,-old-version).

## What are the interceptors?
Interceptors are classes those intercept either requests or responses (or both) and do whatever they would like to do with the intercepted messages. See how to use such interceptor classes in the stub configuration file below.

***
Object: **interceptors**
This object is optional in the stub configuration. If exists, only a single object is acceptable. Under this object the used interceptors have to be defined.
```
{
  "wilmaStubConfiguration": {
    ...,
    "interceptors": [
      { "interceptor" : {...} }
    ]
    ...
  }
}
```

***
Object: **interceptor**

An interceptor object holds the definition of a custom interceptor with its own parameters.
An interceptor class must implement `com.epam.wilma.domain.stubconfig.interceptor.RequestInterceptor` interface or `com.epam.wilma.domain.stubconfig.interceptor.ResponseInterceptor` interface or both.
If the given class implements both interfaces then both the request and the response will be available for the interceptor class.
```
"interceptor" : {
    "name": ...,
    "class": ...,
    "parameters": [ ... ]
}
```
Where 
- `name` - is the name of the interceptor, mandatory field
- `class` - is the name of the interceptor class, will be used to load the class itself, mandatory field
- `parameters` - is an optional array that may hold name/value pairs as parameters for the specific interceptor

***
Examples

You may find some example interceptor classes and configuration files [here](https://github.com/epam/Wilma/tree/master/wilma-functionaltest/resources/interceptor/usage) as part of the Wilma functional tests.