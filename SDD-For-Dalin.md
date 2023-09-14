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

### Document Overview
This document is divided into several sections. The second section talks about the application itself, like the problem it is trying to address, the basic concept of the app, scopes, and limitations of the app. Then section three enlists the specific requirements that the app need to meet to become a Minimum Viable Product (MVP). The fourth second discusses the uses cases of the application. The fifth section talks about the design cosiderations for the app. That is how the application will work. The sixth section discusses the architectural stack of this project. The seventh section will talk about the system design. The eighth section contains the data design for this app. The ninth section discusses about the security aspect or design of the project. The last two sections discusses the release plan and reference.

### Application Overview
The application would be a modular and decoupled e-commerce platform that is easily replicable and easily deployable. There are numerous e-commerce platforms ou there. However, the main purpose of building this was to create a structure that can be easily used by small to medium business owners to build and deploy their own e-commerce website. For this reason, the application has to be dynamic, abstracted, modular, and decoupled. On top of that, it should be built in such a way that it can be deployed with least amount of configurations.

The main purpose of this application would be to facilitate both buying and selling of unknown types of products, because we are trying to build a generic system of e-commerce. Although this application is expected to serve only one vendor, it should make the management of the product lines effortless. The vendor should also be able to sell different types of products using the same platform.

From the buyer's point-of-view, this application should be as effortless as possible. The buyers should be able to purchase something with minimum number of interactions. However, convenience should not compromise the security. The application should take the privacy and confidentiality of the customer as one of its top priorities.

Specific application requirements and major use cases would be discussed later in the document. However, any specific situation may evolve over time and development team may consider adding some feature or reconsider implimenting already mentioned features.

### Specific Requirements
This is an application that is heavily based on interactions (both user and admin) and data. So, the application is expected to do something in a certain way. Also, this is expected to have some features to cater the requirements of the both parties. In our analysis of the requirements, would then segregate the requirements of seller/admin and user/customers.

### Requirements of Seller/Admin
* Add new information
* Modify existing information
* Delete existing information
* Query information
* Dashboard with analysis
* Run additional queries/analysis
* Dashboard for sales analysis
* Send emails to customers

### Requirements of Buyer/User
* Register a new account with email address
* Register a new account with social accounts
* Login to the account
* Reset Password
* Change personal information
* Delete account
* Suspend account
* View all products
* View products based on a category
* View a specific product
* Search for a product
* Add a product to cart
* Remove a product from the cart
* View and modify the cart
* Make payments for the products
* Check the order
* Cancel an order
* Track an order

### Advanced Requirements
* Parties should be able to send messages
* Email subscription system
* Auto email sending
* Chatbot
* Product reporting system
* Complaint system
* Inventory Management System for seller


[ ![](https://github.com/dali0023/dalin/blob/main/public/design/dalin%20er_design.jpg) ](https://github.com/dali0023/dalin/blob/main/public/design/dalin%20er_design.jpg)




<img src="https://github.com/dali0023/dalin/blob/main/public/design/dalin%20er_design.jpg" width="4000" height="2800">




