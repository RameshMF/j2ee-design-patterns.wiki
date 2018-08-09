The _**Value List Handler**_ provides the search and iteration functionality. To perform a search, the Value List Handler uses a _**Data Access Object**_ to execute the query and retrieve the matching results from the database.

It is hard to understand this pattern so my suggestion is to go to _**source code**_ section and have a look at code step by step gives you more clarity. This pattern is divided into a number of sections for simplicity like problem, forces, solution etc.

## Problem
(Problem section describes the design issues faced by the developer)

You have a remote client that wants to iterate over a large results list.

## Forces
_(This section describes Lists the reasons and motivations that affect the problem and the solution. The list of forces highlights the reasons why one might choose to use the pattern and provides a justification for using the pattern)_

* You want to avoid the overhead of using EJB finder methods for large searches.
* You want to implement a read-only use-case that does not require a transaction.
* You want to provide the clients with an efficient search and iterate mechanism over a large results set.
* You want to maintain the search results on the server side.

## Solution

_(Here solution section describes the solution approach briefly and the solution elements in detail)_

Use a Value List Handler to search, cache the results, and allow the client to traverse and select items from the results.
The Value List Handler provides the search and iteration functionality. To perform a search, the Value List Handler uses a Data Access Object to execute the query and retrieve the matching results from the database. This bypasses using the EJB finders for your applications where Business Objects are implemented as entity beans.

I used UML class diagrams to show the basic structure of the solution and the UML Sequence diagrams in this section present the dynamic mechanisms of the solution.

### Class Diagram
digram here
### Sequence Diagram
digram here

## Participants and Responsibilities

**Client -** A Client is any client that needs to execute a query that returns a large set of results. The client can be a presentation-tier component that wants to display search results to a user. The client can also be a session bean that encapsulates the ValueListHandler.

**ValueListIterator -**  A ValueListIterator provides an iteration mechanism with the following methods to iterate over the contents of the ValueList.

**ValueListHandler -**  The ValueListHandler executes the search and obtains the query results, which it manages in a privately held collection represented by the ValueList object. The ValueListHandler creates and manipulates the ValueList collection typically using a Data Access Object. When the client requests the results, the ValueListHandler creates a sub-list from the original ValueList and sends it to the Client. Typically, a ValueListHandler manages a single ValueList. However, ValueListHandler can manage more than one ValueList instances in case it has to combine and handle multiple search results.

**DataAccessObject -**  The ValueListHandler uses the DataAccessObject to access the data source, execute the query, and retrieve the results.

**ValueList -** The ValueList is a collection that holds the results of the query. Typically, you might use a List implementation from the Java Collections API or implement your own custom List based on your needs.

**Value -**  The Value represents a result data object from the search.

