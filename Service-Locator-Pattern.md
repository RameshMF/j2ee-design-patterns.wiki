The service locator design pattern is used when we want to locate various services using JNDI lookup. Considering high cost of looking up JNDI for a service, Service Locator pattern makes use of caching technique. For the first time, a service is required, Service Locator looks up in JNDI and caches the service object. Further lookup or same service via Service Locator is done in its cache which improves the performance of application to great extent The _**Service Locator Pattern**_ is to transparently locate business components and services in a uniform manner.

Spring Framework internally uses Service Locator pattern to manage Dependency Injection.These days, Service Locator isn’t of much use anymore, except in very small proprietary projects. For the rest, use a good dependency injection framework like spring or guice.

Let's discuss how Service Locator Pattern transparently locates business components and services in a uniform manner.

Reading theory is always boring so maybe we can jump to source code section to understand this pattern step by step implementation.

This pattern is divided into a number of sections for simplicity like problem, forces, solution etc.

## Problem
_(Problem section describes the design issues faced by the developer)_

You want to transparently locate business components and services in a uniform manner.

## Forces
_(This section describes Lists the reasons and motivations that affect the problem and the solution. The list of forces highlights the reasons why one might choose to use the pattern and provides a justification for using the pattern)_

* You want to use the JNDI API to look up and use business components, such as enterprise beans and JMS components, and services such as data sources.
* You want to centralize and reuse the implementation of lookup mechanisms for J2EE application clients.
* You want to encapsulate vendor dependencies for registry implementations and hide the dependency and complexity from the clients.
* You want to avoid performance overhead related to initial context creation and service lookups.
* You want to reestablish a connection to a previously accessed enterprise bean instance, using its Handle object.

## Solution
_(Here solution section describes the solution approach briefly and the solution elements in detail)_

Use a Service Locator to implement and encapsulate service and component lookup. A Service Locator hides the implementation details of the lookup mechanism and encapsulates related dependencies.

Application clients can reuse the Service Locator to reduce code complexity, provide a single point of control, and improve performance by providing a caching facility.

## Structure
I used UML class diagrams to show the basic structure of the solution and the UML Sequence diagrams in this section present the dynamic mechanisms of the solution. Below is the class diagram representing the relationships for the Service Locator pattern.