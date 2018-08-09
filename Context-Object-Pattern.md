We can use a _**Context Object**_ to encapsulate state in a protocol-independent way to be shared throughout your application.
Context object pattern encapsulating system data in a _**Context Object**_ allows it to be shared with other parts of the application without coupling the application to a specific protocol.
For example, an HTTP request parameter exists for each field of an HTML form and a Context Object can store this data in a protocol-independent manner while facilitating its conversion and validation. Then other parts of the application simply access the information in the Context Object, without any knowledge of the HTTP protocol. Any changes in the protocol are handled by the Context Object, and no other parts of the application need to change.
A Context Object’s main goal is to share system information in a protocol- independent way, improving the reusability and maintainability of an application.

## Real world examples

Below Context Objects are examples of this pattern
* The is the central interface within a Spring application for providing configuration information to the application.
* SecurityContext is used to store the details of the currently authenticated user and which can further be accessed through the application.
* ServletContext is used to share configuration information with all the servlets.
Let's see how this pattern share system information in a protocol- independent way, improves the reusability and maintainability of an application
This pattern is divided into a number of sections for simplicity like the problem, forces, solution, structure, source code, applicability etc.
Problem
(Problem section describes the design issues faced by the developer)
You want to avoid using protocol-specific system information outside of its relevant context.
Forces
You have components and services that need access to system information.
You want to decouple application components and services from the protocol specifics of system information.
You want to expose only the relevant APIs within a context.
Solution
Use a Context Object to encapsulate state in a protocol-independent way to be shared throughout your application.
Structure
Class Diagram