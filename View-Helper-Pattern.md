**View Helper Pattern**separates the static view such as JSPs from the processing of the business model data. 

Frameworks like **Spring** and Struts **provide** their own tag libraries to encapsulate processing logic in a helper instead of a view such as JSP files. For example, 

* Struts framework provides Tag libraries that allow you to build the view part of the MVC without embedding Java code directly within your application JSPs.
* Spring Framework provides some tags for form bindings, spring security tabs, evaluating errors, setting themes and outputting internationalized messages.

Let's look at the example of Spring form tags In HTML form, you use _spring:form_ tag and bind the controller object via _modelAttribute_.

```xml
<%@ taglib prefix="spring" uri="http://www.springframework.org/tags"%>
<%@ taglib prefix="form" uri="http://www.springframework.org/tags/form"%>
<form:form method="post" modelAttribute="userForm" action="${userActionUrl}">
   <form:input path="name" type="text" />
   <!-- bind to user.name-->
   <form:errors path="name" />
</form:form>
```

This pattern is divided into a number of sections for simplicity like problem, forces, structure, solution, source code etc.

## Problem
_(Problem section describes the design issues faced by the developer)_

You want to separate a view from its processing logic. Mingling control logic, data access logic and formatting logic within view components lead to problems with modularity, reuse, maintenance, and role separation.

## Forces
_(This section describes Lists the reasons and motivations that affect the problem and the solution. The list of forces highlights the reasons why one might choose to use the pattern and provides a justification for using the pattern)_

_You want to use template-based views, such as JSP._
_You want to avoid embedding program logic in the view._
_You want to separate programming logic from the view to facilitate division of labor between software developers and web page designers._

## Solution
_(Here solution section describes the solution approach briefly and the solution elements in detail)_

Use Views to encapsulate formatting code and Helpers to encapsulate view-processing logic. A View delegates its processing responsibilities to its helper classes, implemented as POJOs, custom tags, or tag files. Helpers serve as adapters between the view and the model, and perform processing related to formatting logic, such as generating an HTML table.

The JavaServer Pages Standard Tag Library [JSTL] provides a standard set of tags that support common needs, such as iteration and conditional logic. Using these tags lets you avoid embedding processing logic in the form of scriptlet code in the JSP.

Developing your own helpers, either as custom tags or tag files, will provide benefits too, offering higher-level abstractions that more clearly communicate the intent of your code. Whether you use JSTL or create custom tags, however, the goal is to avoid using helpers as scriptlets. I have created a custom tag you will see in source code section.

## Structure

I used UML class diagrams to show the basic structure of the solution and the UML Sequence diagrams in this section present the dynamic mechanisms of the solution. Below is the class diagram representing the relationships for the Service Locator pattern.

### Class diagram
digram here
### Sequence Diagram
digram here

## Participants and Responsibilities

**Client -** A Client dispatches to the View.

**View -** A View represents and displays information to the Client. The information that is used in a dynamic display is retrieved and converted from a presentation model by helpers.

**Helper1, Helper2 -** A helper encapsulates processing logic for generating and formatting a View. A helper typically adapts a PresentationModel for a view or provides access to the raw data of the PresentationModel. A view works with any number of helpers, typically implemented as Java- Beans, custom tags, or tag files.

**PresentationModel -** The PresentationModel holds the data retrieved from the business service, used to generate the View.

## Source code examples

There are many strategies for this pattern to be used.

**JavaBean Helper Strategy**

The helper is implemented as a JavaBean. Using helpers results in a cleaner separation of the view from the business, processing, and formatting logic in an application since this logic is factored out of the view and into the helper components.

```xml
<jsp:useBean id="welcomeHelper" scope="request"
   class="corepatterns.util.WelcomeHelper" />
<HTML>
   <BODY bgcolor="FFFFFF">
      <c:if test = "${welcomeHelper.nameExists == true}">
         <center>
            <H3>
               Welcome 
               <b>
                  <c:out value='${welcomeHelper.name}'/>
               </b>
               <br><br> 
            </H3>
         </center>
      </c:if>
      <H4>
         <center>Glad you are visiting our site!</center>
      </H4>
   </BODY>
</HTML>
```

The problem with this strategy is that it is difficult to effectively extract implementation details from the view.

**Custom Tag Helper Strategy**

The helper is implemented as a custom tag, which adapts the model for use by the view. Using the Custom Tag Helper strategy requires more upfront work than the JavaBean Helper strategy since custom tag development is moderately complicated.

In this example, we are going to create a custom tag that prints the current date and time. We are performing action at the start of tag

To create the Tag Handler, we are inheriting the TagSupport class and overriding its method doStartTag().To write data for the jsp, we need to use the JspWriter class.

```java
public class MyTagHandler extends TagSupport {
    public int doStartTag() throws JspException {
        JspWriter out = pageContext.getOut(); //returns the instance of JspWriter  
        try {
            out.print(Calendar.getInstance().getTime()); //printing date and time using JspWriter  
        } catch (Exception e) {
            System.out.println(e);
        }
        return SKIP_BODY; //will not evaluate the body content of the tag  
    }
}
```
Let's create the TLD file. _**Tag Library Descriptor**_ (TLD) file contains information of tag and Tag Hander classes. It must be contained inside the _**WEB-INF**_ directory.

```xml
<?xml version="1.0" encoding="ISO-8859-1" ?>  
<!DOCTYPE taglib  
        PUBLIC "-//Sun Microsystems, Inc.//DTD JSP Tag Library 1.2//EN"  
    "http://java.sun.com/j2ee/dtd/web-jsptaglibrary_1_2.dtd">  
  
<taglib>  
  
  <tlib-version>1.0</tlib-version>  
  <jsp-version>1.2</jsp-version>  
  <short-name>simple</short-name>  
  <uri>http://tomcat.apache.org/example-taglib</uri>  
  
<tag>  
<name>today</name>  
<tag-class>com.javatpoint.sonoo.MyTagHandler</tag-class>  
</tag>  
</taglib> 
```

Create the JSP file and let's use the tag in our jsp file. Here, we are specifying the path of tld file directly. But it is recommended to use the uri name instead of the full path of tld file. We will learn about uri later.

It uses _**taglib**_ directive to use the tags defined in the tld file.

```xml
<%@ taglib uri="WEB-INF/mytags.tld" prefix="m" %>  
Current Date and Time is: <m:today/>
```
## Consequences
* Improves application partitioning, reuse, and maintainability
* Improves role separation
* Eases testing
* Helper usage mirrors scriptlets

## Real world examples
* [Structs tab libraries](https://people.apache.org/~germuska/struts-taglib/docs/tlddoc/overview-summary.html)
* [Spring-form JSP Tag Library](https://docs.spring.io/spring/docs/4.2.x/spring-framework-reference/html/spring-form-tld.html)

## References
* [J2EE Design Patterns](http://www.amazon.com/J2EE-Design-Patterns-William-Crawford/dp/0596004273/ref=sr_1_2)
* [Core J2EE Patterns: Best Practices and Design Strategies](https://www.amazon.in/Core-J2EE-Patterns-Practices-Strategies/dp/8177586718?tag=googinhydr18418-21&tag=googinkenshoo-21&ascsubtag=dd96a0fe-332d-495e-a94c-8f6f1cfaece6)

