(Since V1.5.x) Wilma has the possibility of extending its API with additional endpoints - this feature is called as **Service Endpoint Extension** feature. Such additional endpoints will be available at URL: 
```
http://localhost:1234/config/public/services/<externalEndpoint>
```

Note: In this article, it is assumed that the default configuration is in use and Wilma is used on `localhost`,
therefore the Wilma `<standardExternalServiceUrl>` is: `http://localhost:1234/config/public/services/`.

Defining a new Service Endpoint
--
To define an extra external endpoint, create a Wilma Interceptor, and implement the `ExternalWilmaService` interface. This interface has 2 methods: `getHandlers` and `handleRequest`.

**getHandlers** method
## 
The `getHandlers` method tells Wilma, what kind of external services are offered by the plug-in. This method is called when the Wilma Interceptor is loaded. Within this method you need to build up a set of Strings. Every String should contain a name that represents an endpoint extension. This means as many endpoints can be created as you want, within a single Wilma Interceptor.

**handleRequest** method
##
This method is called when Wilma recognize that any of the extension points defined in `getHandlers` call was called.

Example
--

Let's see an example:
```
public class LookAndSayServiceInterceptor implements RequestInterceptor, ExternalWilmaService {

    private static final String HANDLED_SERVICE = "/look-and-say-service";

   /**
     * ExternalWilmaService method implementation - provides the list of requests, this service will handle.
     *
     * @return with the set of handled services.
     */
    public Set<String> getHandlers() {
        return Sets.newHashSet(
                this.getClass().getSimpleName() + HANDLED_SERVICE
        );
    }

    ...

    /**
     * ExternalWilmaService method implementation - entry point to handle the request by the external service.
     *
     * @param httpServletRequest  is the original request
     * @param request             is the request string itself (part of the URL, focusing on the requested service)
     * @param httpServletResponse is the response object
     * @return with the body of the response (need to set response code in httpServletResponse object)
     */
    @Override
    public String handleRequest(HttpServletRequest httpServletRequest, String request, HttpServletResponse httpServletResponse) {
        String myMethod = httpServletRequest.getMethod();
        boolean myCall = request.equalsIgnoreCase(this.getClass().getSimpleName() + HANDLED_SERVICE);

        //set default response
        String response = "{ \"incorrectServiceCall\": \"" + myMethod + ":" + request + "\" }";
        httpServletResponse.setStatus(HttpServletResponse.SC_NOT_FOUND);
        ....
        return response;
    } 
}
```
This example above tells Wilma, that this Interceptor wants to handle an service endpoint extension:  `LookAndSayServiceInterceptor/look-and-say-service`

This means that this service endpoint can be reached by calling this URL:
```
http://localhost:1234/config/public/services/LookAndSayServiceInterceptor/look-and-say-service
```

+ Note: To let Wilma handle this class properly, both any of Request/ResponseInterceptor and the ExternalWilmaService interfaces must be implemented.

+ Note2: See `getHandlers` method on recommendation of how the new service endpoint name is defined. You may define any other extension points, but it is recommended to use your class name first, then your specific endpoint name.

+ Note3: See `handleRequest` method on recommendation of how to check first if the incoming request is proper, and how to set default error response.

How to list all the available active endpoint extensions?
--
In order to list the available services, use this call:
```
GET or POST http://localhost:1234/config/public/services/
```
In response, Wilma will show the map of external services. See example below, when a single external service was registered. In the response, the external-endpoint <-> classname pairs will be listed.
```
{
  "serviceMap": [
    {
      "LookAndSayServiceInterceptor/look-and-say-service": "com.epam.wilma.extras.lookandsayservice.LookAndSayServiceInterceptor"
    }
  ]
}
```

Further Examples
--
For example usage, see `wilma-examples` folder, where there are several example Wilma plugins, and both of them uses this new feature.
 - Example 1: [Look-and-say Service](https://github.com/epam/Wilma/blob/master/wilma-extras/lookAndSayService/README.md)
 - Example 2: [ShortCircuit](https://github.com/epam/Wilma/blob/master/wilma-extras/shortCircuit/README.md)
 - Example 3: [BulkHead](https://github.com/epam/Wilma/blob/master/wilma-extras/bulkhead/README.md)
 - Example 4: [CircuitBreaker](https://github.com/epam/Wilma/blob/master/wilma-extras/circuitBreaker/README.md)
 - Example 5: [RandomErrorGenerator](https://github.com/epam/Wilma/blob/master/wilma-extras/randomErrorGenerator/README.md)
 - Example 6: [ReverseProxy](https://github.com/epam/Wilma/blob/master/wilma-extras/reverseProxy/README.md)
 - Example 7: [Replicator](https://github.com/epam/Wilma/blob/master/wilma-extras/replicator/README.md)
 - Example 8: [MockJsonService](https://github.com/epam/Wilma/blob/master/wilma-extras/mockJsonService/README.md)
