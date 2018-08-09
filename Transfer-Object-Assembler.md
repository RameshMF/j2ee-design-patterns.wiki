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

### Class diagram
digram here
### Sequence Diagram
digram here

## Participants and Responsibilities
**Client -** Client invokes the TransferObjectAssembler to obtain the application model data. The Client can be a component of the presentation tier or can be a Session Façade that provides the remote access layer for the clients accessing the TransferObjectAssembler. 

**TransferObjectAssembler -**  The TransferObjectAssembler is the main class of this pattern. The TransferObjectAssembler constructs a new composite transfer object based on the requirements of the application when the client requests the application model data.

**ApplicationModel -**  The ApplicationModel object is a composite Transfer Object that is constructed by the TransferObjectAssembler and returned to the Client.

**BusinessObject -**  BusinessObject represents a Business Object that provides Transfer Objects to the TransferObjectAssembler to assemble the ApplicationModel.

**SessionFacade  -** The SessionFacade represents a Session Facade that provides part of the data required to construct the ApplicationModel transfer object.

**DataAccessObject -**  DataAccessObject represents a Data Access Object, used when the TransferObjectAssembler needs to obtain data directly from the persistent store.

**Service -**  The Service is any arbitrary service object including an Application Service in the business tier that provides the data required to construct the ApplicationModel object.

## Source Code
_(This section includes source code implementations and code listings for the patterns)._

**Implementing the Transfer Object Assembler**

Consider a _**project management application**_ where a number of business-tier components define the complex model. Suppose a client wants to obtain the model

data composed of data from various business objects, such as:

* Project information from the Project component

* Project manager information from the ProjectManager component

* List of project tasks from the Project component

* Resource information from the Resource component.



Step 1: Create Composite Transfer Object Class

A Transfer Object Assembler pattern can be implemented to assemble this composite transfer object.