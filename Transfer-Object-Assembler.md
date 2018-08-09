Use a _**Transfer Object Assembler**_ to build an application model as a composite Transfer Object. The Transfer Object Assembler aggregates multiple Transfer Objects from various business components and services and returns it to the client.

This pattern is divided into a number of sections for simplicity like a problem, forces, solution, class diagram, sequence diagram etc.

## Problem
_(Problem section describes the design issues faced by the developer)_

You want to obtain an application model that aggregates transfer objects from several business components.

## Forces
_(This section describes Lists the reasons and motivations that affect the problem and the solution. The list of forces highlights the reasons why one might choose to use the pattern and provides a justification for using the pattern)_

* You want to encapsulate business logic in a centralized manner and prevent implementing it in the client.
* You want to minimize the network calls to remote objects when building a data representation of the business-tier object model.
* You want to create a complex model to hand over to the client for presentation purposes.
* You want the clients to be independent of the complexity of model implementation, and you want to reduce coupling between the client and the business components.

## Solution
(Here solution section describes the solution approach briefly and the solution elements in detail)

Use a Transfer Object Assembler to build an application model as a composite Transfer Object. The Transfer Object Assembler aggregates multiple Transfer Objects from various business components and services and returns it to the client.

## Structure
I used UML class diagrams to show the basic structure of the solution and the UML Sequence diagrams in this section present the dynamic mechanisms of the solution. Below is the class diagram representing the relationships for the Service Locator pattern.