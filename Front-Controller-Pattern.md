The front controller design pattern is used to provide a centralized request handling mechanism so that all requests will be handled by a single handler. This handler can do the authentication/ authorization/ logging or tracking of request and then pass the requests to corresponding handlers. Following are the entities of this type of design pattern.

The best example of this pattern is Spring MVC _**org.springframework.web.servlet.DispatcherServlet**_ is a front controller who handles all the user request and processes the request as per there mapping. Let's discuss how _**Front Controller Pattern**_ provides a centralized request handling mechanism so that all requests will be handled by a single handler.

It is hard to understand this pattern so my suggestion is to go to _**source code section**_ and have a look at source code step by step gives you more clarity.

| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes |
This pattern is divided into a number of sections for simplicity like a problem, forces, solution, source code etc.
Table of content
* Problem
* Forces
* Solution
* Explanation
* Structure - Class Diagram, Sequence Diagram
* Participants and Responsibilities
* Implementation
* Consequences
* Applicability
* Real world examples
* References

## Problem

_(Problem section describes the design issues faced by the developer)_

You want a centralized access point for presentation-tier request handling.

## Forces

_(This section describes Lists the reasons and motivations that affect the problem and the solution. The list of forces highlights the reasons why one might choose to use the pattern and provides a justification for using the pattern)_

* You want to avoid duplicate control logic.
* You want to apply common logic to multiple requests.
* You want to separate system processing logic from the view.
* You want to centralize controlled access points into your system.

## Solution

_(Here solution section describes the solution approach briefly and the solution elements in detail)_

Use a Front Controller as the initial point of contact for handling all related requests. The Front Controller centralizes control logic that might otherwise be duplicated and manages the key request handling activities.

## Explanation

**In plain words**

The front controller design pattern is used to provide a centralized request handling mechanism so that all requests will be handled by a single handler. This handler can do the authentication/ authorization/ logging or tracking of request and then pass the requests to corresponding handlers. Following are the entities of this type of design pattern.

**Wikipedia says**

The front controller software design pattern is listed in several pattern catalogs and related to the design of web applications. It is "a controller that handles all requests for a website", which is a useful structure for web application developers to achieve the flexibility and reuse without code redundancy.

## Structure
### Class Diagram
digram here
### Sequence Diagram
digram here

## Participants and Responsibilities

**FrontController -**  The FrontController is the initial contact point for handling requests in the system. It delegates to an ApplicationController to perform action and view management.

**ApplicationController -**  An ApplicationController is responsible for action and view management, including locating and routing to the specific actions that will service a request, and finding and dispatching to the appropriate view.

**Command -**  A Command performs the action that handles the request.

**View -** A View represents the display returned to the client.

## Implementation

**Step 1 :** Create Views- HomeView, StudentView, ErrorView,DashboardView java classes.

````java
public class HomeView {
    public void show() {
        System.out.println("Displaying Home Page");
    }
}

public class StudentView {
    public void show() {
        System.out.println("Displaying Student Page");
    }
}

public class ErrorView {
    public void show() {
        System.out.println("Displaying Error Page");
    }
}

public class DashboadView {
    public void show() {
        System.out.println("Displaying Dashboad Page");
    }
}
````

**Step 2:** Create Dispatcher - Dispatcher.java

```java
public class Dispatcher {
    private StudentView studentView;
    private HomeView homeView;
    private DashboardView dashboardView;
    private ErrorView errorView;

    public Dispatcher() {
        studentView = new StudentView();
        homeView = new HomeView();
        dashboardView = new DashboardView();
        errorView = new ErrorView();
    }

    public void dispatch(String request) {
        if (request.equalsIgnoreCase("STUDENT")) {
            studentView.show();
        }
        if (request.equalsIgnoreCase("DASHBOARD")) {
            dashboardView.show();
        }
        if (request.equalsIgnoreCase("HOME")) {
            homeView.show();
        } else {
            errorView.show();
        }
    }
}
```

**Step 3 :**  Create FrontController - FrontController.java

```java
public class FrontController {

    private Dispatcher dispatcher;

    public FrontController() {
        dispatcher = new Dispatcher();
    }

    private boolean isAuthenticUser() {
        System.out.println("User is authenticated successfully.");
        return true;
    }

    private void trackRequest(String request) {
        System.out.println("Page requested: " + request);
    }

    public void dispatchRequest(String request) {
        //log each request
        trackRequest(request);

        //authenticate the user
        if (isAuthenticUser()) {
            dispatcher.dispatch(request);
        }
    }
}
```

**Step 4:** Use the FrontController to demonstrate Front Controller Design Pattern - FrontControllerPatternDemo.java

```java
public class FrontControllerPatternDemo {
   public static void main(String[] args) {
   
      FrontController frontController = new FrontController();
      frontController.dispatchRequest("HOME");
      frontController.dispatchRequest("STUDENT");
      frontController.dispatchRequest("DASHBOARD");
      frontController.dispatchRequest("ERROR");
   }
}
```

View or download source code of this pattern on my Github repository.

[https://github.com/RameshMF/j2ee-design-patterns](https://github.com/RameshMF/j2ee-design-patterns)

## Consequences

* Centralizes control
* Improves manageability
* Improves reusability
* Improves role separation

## Applicability

Use the Front Controller pattern when
* you want to encapsulate common request handling functionality in single place.
* you want to implement dynamic request handling i.e. change routing without modifying the code.
* make web server configuration portable, you only need to register the handler web server specific way.

## Real world examples

* [Apache Struts](https://struts.apache.org/)
* [Spring - DispatcherServlet](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/servlet/DispatcherServlet.html)

## References

* [J2EE Design Patterns](http://www.amazon.com/J2EE-Design-Patterns-William-Crawford/dp/0596004273/ref=sr_1_2)
* [Core J2EE Patterns: Best Practices and Design Strategies, J2EE](https://www.amazon.in/Core-J2EE-Patterns-Practices-Strategies/dp/8177586718?tag=googinhydr18418-21&tag=googinkenshoo-21&ascsubtag=dd96a0fe-332d-495e-a94c-8f6f1cfaece6)
* [http://www.corej2eepatterns.com](http://www.corej2eepatterns.com/BusinessDelegate.htm)
