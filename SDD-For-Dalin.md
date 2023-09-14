Table of Contents:
* [Introduction]()
     - [Purpose]()
     - [Scope]()
     * [Terminologies]()
     * [Contributor]()
     * [Document Overview]()
* [Application Overview]()
* [Specific Requirements]()
       * [Requirements of Seller/Admin]()
       * [Requirements of Buyer/User]()
       * [Advanced Requirements]()
* [Major Use Cases]()
    * [User Authentication System]()
    * [Product Management System]()
    * [Cart Management System]()
    * [Order Management System]()
* [Domain Class Diagram]()
* [Design Considerations]()
* [Architectural Design]()
* [System Design]()
* [Database Design]()
* [Security Design]()
    * [Authentication and Authorization]()
    * [Password Management Policy]()
    * [Additional Identity Management Features]()
    * [Data at Rest]()
    * [Data in Transit]()
    * [Logging and Monitoring]()
* [Release Plan]()
* [References]()
* [Appendices]()

### Introduction
The Software Design Document (SDD) for any application is expected to provide detailed information about the application in focus.

### Purpose:
The purpose of this document remains in line with that common purpose. This document is expected to provide it's readers a detailed view of the specific problems that the application is looking to solve, high-level view of the architectural design, system design, data design, security aspect and most important the use cases that the application is willing to address.

### Scope
This document will provide a reference point for designing the actual software. This document will work as a proof of concept and would to demonstrate the operational feasibility of the project. This document should not be used as the alternative for financial feasibility analysis rather can lay the foundation for that.

The scope of the application would be for a single vendor but should facilitate different types of product categories. The target customer of the application is scoped by the will of the vendor and would facilitate only the customers who are willing to buy products online.

<html>
<body>
<!--StartFragment--><h3 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.25em; font-weight: var(--base-text-weight-semibold, 600); line-height: 1.25; color: rgb(31, 35, 40); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Terminologies</h3><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px; color: rgb(31, 35, 40); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">The following table contains a brief summary of each of the terminologies or tech jargons used in this document. Keep this handy if you are a non-tech person.</p>

Term | Explanation/Definition
-- | --
Web Service | Web based application that provides just data rather than providing actual page
REST | Representational State Transfer. Software architecture standard to help interacting web services

<!--EndFragment-->
</body>
</html>

### Contributor
The following person(s) are(is) the contributor(s) for this document:

Md. Hussainul Islam Sajib: [dali0023@algonquinlive.com](mailto:dali0023@algonquinlive.com).

Mrs Tanzina Akter: [tanzina3615@gmail.com](mailto:tanzina3615@gmail.com).








