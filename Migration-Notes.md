# Overview
Here are notes for the Struts 1 to Spring Web MVC conversion done in 2018-2019

***

# Migrating JSPs
## Bean Taglib
### `<bean:define>`
Define has no complete equivalent in Spring. Instead a custom solution must be reached. `c:set` is a close equivalent

### `<bean:message>` -> `<spring:message>`
Instead of the key attribute, spring message uses code. If you would like to add a default message, add a text attribute.
`<bean:message key="message.key" />` becomes
`<spring:message code="message.key" text="default message" />`

### `<bean:resource>`
Similar to `bean:define`, this tag may not have a 1 to 1 relationship with spring tags, but `c:set` can probebly provide similar functionality

### `<bean:size>` -> `<c:set>` and `${fn:length}`
Similar to `bean:define`,  this tag may not have a 1 to 1 relationship with spring tags, but `c:set` and `${fn:length}` can probably provide similar functionality

### `<bean:write>` -> `<c:out>`
Instead of specifying a name attribute (object name) and a property attribute (field within that object), just specify a value attribute with the full path to the field.
`<bean:write name="test" property="testName" />` becomes `<c:out value="${test.testName}" />`

## Html Taglib
https://people.apache.org/~germuska/struts-taglib/docs/tlddoc/html/tld-summary.html

https://docs.spring.io/spring/docs/4.2.x/spring-framework-reference/html/spring-form-tld.html#spring-form.tld.button
### `<html:base>`
Needs more research

### `<html:button>`
Consider replacing with a regular html button, or `<form:button>`

### `<html:checkbox>` -> `<form:checkbox>`
Needs more research

### `<html:hidden>` -> `<form:hidden>`
Instead of name and property attributes being specified for an object field, list the full path under the path attribute
`<html:hidden name="patient" property="fName"/>` becomes `<form:hidden path="${patient.fName}" />`

### `<html:html>`
Needs more research

### `<html:javascript>`
Needs more research

### `<html:multibox>`
Needs more research

### `<html:option>` -> `<form:option>`
Looks to be a close equivalent

### `<html:options>` -> `<form:options>`
attribute items is collection of options

### `<html:optionsCollection>` -> `<form:options>`
attribute items is collection of options

### `<html:password>` -> `<form:password>`
Instead of name and property attributes being specified for an object field, list the full path under the path attribute
`<html:password name="user" property="username"/>` becomes `<form:password path="${user.username}" />`

### `<html:radio>` -> `<form:radiobutton>`
Needs more research

### `<html:select>` -> `<form:select>`
Instead of name and property attributes being specified for an object field, list the full path under the path attribute
`<html:select name="formName" property="testId"/>` becomes `<form:selectpath="${formName.testId}" />`

### `<html:text>`
Needs more research

### `<html:textarea>` -> `<form:textarea>`
Instead of name and property attributes being specified for an object field, list the full path under the path attribute
`<html:textarea name="test" property="description"/>` becomes `<form:textarea ="${test.description}" />`

## App Taglib
App taglib appears to mostly mirror html taglib. the same fixes should hopefully suffice. IF THEY DO, REMOVE THIS FROM JAVA, WEB.XML, AND EVERY JSP

## Ajax Taglib
Needs more research

***

# Migrating Actions
Migrating actions tends to be more complex than migrating jsps and will require the largest amount of personalized code rewrite. Here are some general tips.

### Check RequestMapping
The RequestMapping annotation acts as the bridge from a url to a methd. ensure the method specified in it is correct for the url (can provide a single option to method or a list like {RequestMapping.GET, RequestMapping.POST})

###  Create Intermediate Controllers 
Many actions do not directly inherit from BaseAction and we can use similar inheritance in our controllers

### Create Intermediate Forms
Currently forms are made so each form contains every object/field it uses. Many forms will have overlap in their fields and instead of creating them in each, an abstract form could instead be made.

### form.setFormAction
This method allows us to store what url this form should be submitted to by default. This assumes that the jsp has  `<form:form modelAttribute="form" action='${form.formAction}'` at the very least

### Migrate Errors
Errors now use a spring mechanism, not a struts one. Migrate the functionality to spring and call saveErrors(errors, form) to save the errors into the form. They will be accessed in actionError.jsp (errors can also be attached directly to the request, and actionError will pick them up)

### findLocalForward
findLocalForward is a method to direct the user to the right view. We return a ModelAndView here but spring has more than just this as an option.

When the ModelAndView is created with a tiles definition as its viewname, it will grab that view from tiles. If the viewname is a url (ie "LoginPage.do", it must have "redirect:" or "forward:" appended to it or it will error. Some of the generated controllers will error like this. Either add forward, redirect, or list the tiles definition directly depending on what functionality is required. Redirect will not preserve objects like errors in the request. Forward may or may not preserve objects like errors in the request (depending on if the forwarded controller checks for and preserves errors in the request before doing setup of the form). Providing a tiles definition will preserve objects in the request, but may not setup the page form again which could cause errors.

