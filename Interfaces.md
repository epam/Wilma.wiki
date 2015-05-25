Several interfaces are defined in Wilma to make the possibility of extending its functionality.

#### Condition Checker Interface
```
package com.epam.wilma.domain.stubconfig.dialog.condition.checker;

import com.epam.wilma.domain.http.WilmaHttpRequest;
import com.epam.wilma.domain.stubconfig.parameter.ParameterList;

public interface ConditionChecker {

    /**
     * Evaluates a condition defined in the stub configuration.
     * @param request the request message that will be checked
     * @param parameters the parameter list the condition checker needs
     * @return true if condition is true, false otherwise
     */
    boolean checkCondition(WilmaHttpRequest request, final ParameterList parameters);
}
```
#### Template Generator Interface
```
package com.epam.wilma.domain.stubconfig.dialog.response.template;

public interface TemplateGenerator {

    /**
     * Generates a stub response template, which can be use for response generation in stub module of Wilma.
     * @return with the generated template as byte array
     */
    byte[] generateTemplate();
}
```
#### Template Formatter Interface
```
package com.epam.wilma.domain.stubconfig.dialog.response.template;

import com.epam.wilma.domain.http.WilmaHttpRequest;
import com.epam.wilma.domain.stubconfig.parameter.ParameterList;
import com.epam.wilma.domain.stubconfig.sequence.WilmaSequence;

/**
 * Interface for stub template's formatter mechanism. All of the template formatters need to implement this interface.
 */
public interface TemplateFormatter {

    /**
     * Formats a template with the given parameters.
     * @param wilmaRequest is a specific object, which contains the request headers and the uncompressed request body.
     * @param templateResource is the specified template which will be modified by the formatter
     * @param params is the necessary parameters of the template formatter class
     * @param sequence is that object which contains the history of the actual request - null if message belongs to no sequence
     * @throws Exception if error occurs, it will be caught by the stub mechanism
     * @return with the formatted template resource
     */
    byte[] formatTemplate(WilmaHttpRequest wilmaRequest, byte[] templateResource, final ParameterList params, final WilmaSequence sequence) throws Exception;
}
```
#### Request Interceptor Interface
```
package com.epam.wilma.domain.stubconfig.interceptor;

import com.epam.wilma.domain.http.WilmaHttpRequest;
import com.epam.wilma.domain.stubconfig.parameter.ParameterList;

public interface RequestInterceptor {

    /**
     * Intercepts and processes an incoming WilmaHttpRequest.
     * @param request the request to be processed
     * @param parameters the list of parameters configured from the stub configuration
     */
    void onRequestReceive(WilmaHttpRequest request, ParameterList parameters);
}
```
#### Response Interceptor Interface
```
package com.epam.wilma.domain.stubconfig.interceptor;

import com.epam.wilma.domain.http.WilmaHttpResponse;
import com.epam.wilma.domain.stubconfig.parameter.ParameterList;

public interface ResponseInterceptor {

    /**
     * Intercepts and processes an incoming WilmaHttpResponse.
     * @param response the request to be processed
     * @param parameters the list of parameters configured from the stub configuration
     */
    void onResponseReceive(WilmaHttpResponse response, ParameterList parameters);
}
```
#### Sequence Handler Interface
```
package com.epam.wilma.domain.stubconfig.sequence.handler;
import java.util.Map;

import com.epam.wilma.domain.http.WilmaHttpRequest;
import com.epam.wilma.domain.stubconfig.parameter.ParameterList;
import com.epam.wilma.domain.stubconfig.sequence.WilmaSequence;

/**
 * Handle a group of sequences based on a given logic. A group means those sequence objects which comes from the same sequence type.
 */
public interface SequenceHandler {

    /**
     * This method tries to find a WilmaSequence which belongs to the given request. If the request doesn't belong to any sequence, it will return with null.
     * @param request will be handled
     * @param store contains the collection of existing sequences.
     * @param parameters the parameter list the sequence handler needs
     * @return with the key of searched sequence. It could be null!
     */
    String getExistingSequence(final WilmaHttpRequest request, final Map<String, WilmaSequence> store, final ParameterList parameters);

    /**
     * Create a new key which is unique in a type of sequences.
     * @param request will be handled
     * @param parameters the parameter list the sequence handler needs
     * @return with a new key.
     */
    String generateNewSequenceKey(final WilmaHttpRequest request, final ParameterList parameters);
}

```