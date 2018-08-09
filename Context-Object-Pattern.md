We can use a _**Context Object**_ to encapsulate state in a protocol-independent way to be shared throughout your application.
Context object pattern encapsulating system data in a _**Context Object**_ allows it to be shared with other parts of the application without coupling the application to a specific protocol.

For example, an HTTP request parameter exists for each field of an HTML form and a Context Object can store this data in a protocol-independent manner while facilitating its conversion and validation. Then other parts of the application simply access the information in the Context Object, without any knowledge of the HTTP protocol. Any changes in the protocol are handled by the Context Object, and no other parts of the application need to change.
A Context Object’s main goal is to share system information in a protocol- independent way, improving the reusability and maintainability of an application.

## Real world examples

Below Context Objects are examples of this pattern
* The [ApplicationContext ](https://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/context/ApplicationContext.html) is the central interface within a Spring application for providing configuration information to the application.
* [ SecurityContext](https://docs.oracle.com/javaee/7/api/javax/ws/rs/core/SecurityContext.html) is used to store the details of the currently authenticated user and which can further be accessed through the application.
* [ServletContext ](https://docs.oracle.com/javaee/6/api/javax/servlet/ServletContext.html)is used to share configuration information with all the servlets.

Let's see how this pattern share system information in a protocol- independent way, improves the reusability and maintainability of an application
This pattern is divided into a number of sections for simplicity like the problem, forces, solution, structure, source code, applicability etc.

## Problem
(_Problem section describes the design issues faced by the developer_)

You want to avoid using protocol-specific system information outside of its relevant context.

## Forces
* You have components and services that need access to system information.
* You want to decouple application components and services from the protocol specifics of system information.
* You want to expose only the relevant APIs within a context.

## Solution
Use a Context Object to encapsulate state in a protocol-independent way to be shared throughout your application.

## Structure

### Class Diagram
digram here
### Sequence Diagram
digram here

## Participants and Responsibilities
A _**Client**_ uses a _**ContextFactory**_ to create a _**ContextObject**_ using a _**ProtocolInterface**_. The _**ContextObject**_ shields the surrounding application components and services from the underlying details of the ProtocolInterface.

**Client :** Creates an object with ProtocolInterface.

**ProtocolInterface :** An object that exposes protocol or tier-specific details.

**ContextFactory :** A ContextFactory creates a protocol- and tier-independent 

**ContextObject :** ContextObject ContextObject is a generic object used to share domain-neutral state throughout an application.

## Sample code
There are numerous strategies to implement a Context Object, so these strategies are grouped based on the type of Context Object being created.
When a _**ContextObject**_ encapsulates request state, it is also referred to as a _**RequestContext.**_

In the below example,_**HttpServletRequest**_ is a protocol-specific Request object and should have limited exposure within an application.
The _**ContextFactory**_ creates a RequestContext_**(ContextObject)**_ and transfers state into it from the HttpServletRequest.
The data in the RequestContext typically goes through an initial form-level validation at this point; for example, a check for empty fields or a check for a credit card number having the correct number of digits. As business processing is performed, the ContextObject state will typically go through the second round of validation that is business-related, such as whether a value is within an appropriate range.
The relevant request state is transferred into a standard _**Map**_ implementation, which is passed around.

```java
public class FrontController extends HttpServlet {
    ...
    private void processRequest(HttpServletRequest request,
            HttpServletResponse response) throws ServletException,
        java.io.IOException {

            // create RequestContext object using Map Strategy
            Map requestContextMap = new HashMap(request.getParameterMap());
            Dispatcher dispatcher = new Dispatcher(request, response);
            requestContextMap.put("dispatcher", dispatcher);

            // Create ApplicationController instance
            ApplicationController applicationController =
                new ApplicationControllerImpl();

            // Request processing
            ResponseContext responseContext =
                applicationController.handleRequest(requestContextMap);

            // Response processing
            applicationController.handleResponse(requestContextMap,
                responseContext);
        }
        ...
}
```
## Applicability
1. In layered Architecture, if we want to share system information across different System layers then use this design pattern.

## References
* [J2EE Design Patterns](http://www.amazon.com/J2EE-Design-Patterns-William-Crawford/dp/0596004273/ref=sr_1_2)
* [Core J2EE Patterns: Best Practices and Design Strategies](https://www.amazon.in/Core-J2EE-Patterns-Practices-Strategies/dp/8177586718?tag=googinhydr18418-21&tag=googinkenshoo-21&ascsubtag=dd96a0fe-332d-495e-a94c-8f6f1cfaece6)