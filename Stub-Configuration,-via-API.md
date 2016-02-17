Since 1.5 version of Java Service API library, it is possible to configure the stub from the code, without actually using any XML configuration.  

The main approach is the following:
```
//use some imports from wilma-service-api.jar
import com.epam.wilma.service.configuration.stub.WilmaStub;
import com.epam.wilma.service.configuration.stub.WilmaStubBuilder;

//you need connection to Wilma Service
//Note: in properties, wilma.host and wilma.port (the internal port) should be specified
private WilmaService wilmaService = new WilmaService(myComponent.getProperties());

//build up a configuration
WilmaStub wilmaStub = new WilmaStubBuilder()
    .forRequestsLike().comingFrom("localhost")
    .willRespondWith().plainTextResponse("blah")
    .build();

//then just upload this to Wilma Service
boolean b =  wilmaService.uploadStubConfiguration(wilmaStub.toString());
//b will be true if upload was success, otherwise false
```

When creating the stub configuration, we have the following possibilities:

`new WilmaStubBuilder().forRequestsLike()` - Use this, if you would like to build up a dialog descriptor: a request condition and a response descriptor.

`new WilmaStubBuilder().forAnyRequest()` - Use this, if you don't want to use any dialog descriptor, just interceptors.

If you selected `forRequestsLike()` you have the following possibilities:
- `.andStart() .... .andEnd()` - The outcome of the conditions between them will be connected with arithmetical AND function.
- `.orStart() .... .orEnd()` - The outcome of the conditions between them will be connected with arithmetical OR function.
- `.notStart() .... .notEnd()` - The outcome of the (single) condition between them will be negated.


To be Continued ...