In enterprise applications, a majority of the processing is done in a synchronous manner. A client invokes a business service and waits until the business service returns from processing. However, the business processing in some use cases takes considerable time and resources. The business processing might even span applications, possibly integrating with applications inside and outside the enterprise. For these long-lived processes, it is not feasible for application clients to wait until the business processing completes so in this case we want to invoke services asynchronously.

Some long-running use cases take a long time. Instead of blocking the users, we can run these asynchronously JMS is a good example of** Service Activator Pattern - JMS (Java Message Service) is an API that provides the facility to create, send and read messages. It provides loosely coupled reliable and asynchronous communication.**

This pattern is divided into a number of sections for simplicity like problem, forces, solution etc.

## Problem

_(Problem section describes the design issues faced by the developer)_

You want to invoke services asynchronously.

## Forces

_(This section describes Lists the reasons and motivations that affect the problem and the solution. The list of forces highlights the reasons why one might choose to use the pattern and provides a justification for using the pattern)_

* You want to invoke business services, POJOs, or EJB components in an asynchronous manner.
* You want to integrate publish/subscribe and point-to-point messaging to enable asynchronous processing services.
* You want to perform a business task that is logically composed of several business tasks.

Solution

_(Here solution section describes the solution approach briefly and the solution elements in detail)_

Use a Service Activator to receive asynchronous requests and invoke one or more business services.

The Service Activator is implemented as a JMS Listener and delegation service that can listen to and receive JMS messages.

## How this pattern works?

Any client that needs to asynchronously invoke a business service, such as an EJB or a POJO service, creates and sends a message to the Service Activator. The Service Activator receives the message and parses it to interpret the client request. Once the client’s request is unmarshalled, the Service Activator identifies and locates the correct business service component and invokes it to process the client’s request asynchronously.

After the processing is completed, the client might want to receive the results. To inform the client about the outcome of the processing, the Service Activator can send a response to the client. This response can indicate to the client whether the processing was successful and provide the results or a handle to the results. In case of a failure in processing, the response can include the details of the failure.

The details can indicate how the client can recover, whether by either resubmitting the request or by rectifying the problems causing the failure. The Service Activator might use a Service Locator to locate a business component.

## Structure

I used UML class diagrams to show the basic structure of the solution and the UML Sequence diagrams in this section present the dynamic mechanisms of the solution. Below is the class diagram representing the relationships for the Service Locator pattern.

### Class diagram
digram here
### Sequence Diagram
digram here