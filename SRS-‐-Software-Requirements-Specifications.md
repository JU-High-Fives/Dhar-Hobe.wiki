# Dhar Hobe - A Bangladeshi Renting System

*Created by `IA` `SB` `JF` `AA` `FR`*

*December 2023*

# Chapter 1: Introduction

## 1.1 **Purpose**

This document is about the software requirements for “Dhar hobe”, a Bangladeshi Online Product Renting System, version 1.0. In our system, individuals have the option to both request the borrowing of categorized products for a specified period and lend out their own items. The system proves mutually beneficial for both parties, as the renter gains income while the rentee saves money by opting for temporary product use instead of purchasing it outright. The mission of this system is to help people and businesses make the most of their stuff, reduce environmental impact by shared consumption, and build a collaborative community that believes in access over ownership. This document aims to give a complete overview of what's needed for the entire product renting system. It outlines the features, performance expectations, limits, and connections necessary for developing, implementing, and maintaining the product renting software. More importantly, it covers the whole system and not just specific parts.

## 1.2 **Intended Audience**

The Software Requirements Specification is designed to cater to a diverse audience involved in the development and utilization of the Product Renting System. The primary stakeholders include:
* Administrators: responsible for system management
* Business Analysts (BAs): tasked with understanding and defining business requirements
* Project Managers (PMs): overseeing the development process
* Developers: engaged in coding and implementation
* QA/QC Engineers: ensuring product quality
* End-users(Renters and Rentees): interacting with the rental platform.
* Marketing Staff: responsible for promoting the product renting system
* Testers: responsible for validating system functionality
* Potential investors: interested in gaining insights into the project's scope and requirements. 

By tailoring information to each group's specific needs, the SRS aims to foster a shared understanding among the diverse stakeholders involved in the development and utilization of the Product Renting System.


## 1.3 **Intended Use**
The intended audience of our SRS has been declared in the previous section. In this section, we will discuss how they can use the SRS for better understanding.

### 1.3.1 **Administrators**
* They will use the SRS to understand system requirements, deployment considerations, and potential administrative tasks associated with the Product Renting System.

### 1.3.2 **Business Analysts(BAs)**
* BAs play a crucial role in understanding business needs and translating them into functional requirements.
* The SRS provides detailed information about the business logic, user interactions, and functional specifications, aiding BAs in their analysis and documentation.

### 1.3.3 **Project Managers(PMs)**
* Project managers use the SRS to understand the scope of the project, user needs, and constraints. 
* They ensure that the project aligns with user expectations and oversee that the development process meets the specified requirements.

### 1.3.4 **Developers**
* They will use the provided functional requirements to build the system features and ensure compliance with specified constraints.

### 1.3.5 **QA/QC Engineers**
* Quality assurance and quality control engineers focus on ensuring the reliability and performance of the system.
* The SRS provides a basis for developing test cases and validating that the implemented system meets the specified quality standards.

### 1.3.6 **End Users(Renters and Rentees)**
* For users (renters and rentees), their interaction with the system primarily occurs through the functional requirements.

### 1.3.7 **Stakeholders (Leadership, Sales, Marketing)**
* Stakeholders refer to the SRS to understand the product scope, target user classes, and characteristics.

### 1.3.8 **Testers**
* Testers utilize the SRS to create test scenarios, validate expected system behaviors.
* They ensure that the system meets the specified functional and non-functional requirements.

### 1.3.9 **Investors**
* Investors are interested in understanding the project's scope, potential returns, and associated risks.
* The SRS offers a comprehensive overview of the Product Renting System, helping investors make informed decisions about supporting the project.


## 1.4 **Product Scope**
The product renting system is like an online shop where people can share things they own with others. It lets you lend your stuff to someone who needs it for a while and also helps you find things to borrow without buying them.

### 1.4.1 **Purpose:**
This system is made to help people earn money by renting out things they don't use often. It also helps others find what they need without having to buy it outright.

### 1.4.2 **Benefits and Objectives:**
* Helping People Make Money: It allows people to make some extra cash by sharing their things.
* Making Borrowing Easy: It makes it easy for people to find and borrow things they need for a short time.
* Building Trust: By letting people give reviews, it helps everyone trust each other more.
* Growing the Marketplace: By offering many different things to borrow, it makes the system more popular and helps everyone make more money.
* Keeping Up with Changes: It keeps up with the trend of using things temporarily instead of owning them.

### 1.4.3 **Alignment with Corporate Goals:**
This system fits our goals of trying new things, reaching more people, and making sure we give customers what they want. It's a way for us to grow our business by offering a helpful place for people to share things.

### 1.4.4 **Relating to Business Strategies:**
By creating this system, we're expanding how we do business. We're trying to make it easy for people to share and borrow things, which is becoming more and more common. This helps us be known for offering new and smart ways of sharing stuff.


## 1.5 **Risk Definition**
The Software Requirement Specification of risk in potential that users (both renters and rentees) may not fully adhere to platform policies, terms of use, or ethical guidelines. This non-compliance could lead to issues reported to administrators, impacting the seamless experience intended for all participants and potentially compromising the overall integrity of the Product Renting System.

### 1.5.1 **User Inactivity**
Risk that users (both renters and rentees) may not actively participate, potentially affecting the collaborative community-building aspect and the overall success of the platform.

### 1.5.2 **Administrator Workload**
Risk that administrators may face a high workload, especially in handling user issues and enforcing policies, potentially impacting the seamless experience for participants.

### 1.5.3 **Communication Breakdown**
Risk that stakeholders may interpret the SRS differently, potentially leading to misalignment in project understanding and objectives.

### 1.5.4 **Limited User Reference**
Risk that users may not refer to the SRS directly, potentially resulting in a disconnect between their expectations and the delivered system.

### 1.5.5 **Changes in Project Scope**
Risk that unforeseen changes in project scope and requirements may not be promptly reflected in the SRS, leading to potential misguidance for developers, testers, and project managers.

### 1.5.6 **Changing Stakeholder Needs**
Risk that evolving stakeholder needs and priorities may not be adequately reflected in the initially tailored SRS, requiring ongoing communication and updates.

### 1.5.7 **Security Vulnerabilities**
Risk that potential security vulnerabilities may arise, posing a threat to user data, financial transactions, and the overall integrity of the platform, necessitating robust security measures.

---

# Chapter 2: Overall Description

## 2.1 **User Classes and Characteristics**
In this product renting system, user classes can be distinguished to cater to the specific roles and needs of renters, rentees, and administrators:

### 2.1.1 User Class: Renters

**Characteristics:**
* Actively browse the platform to explore products.
* Engage in the selection process, evaluating various products.
* Initiate transactions by requesting to borrow specific products, starting the interaction with product owners.
* Communicate to clarify product details, negotiate terms, and coordinate the borrowing process.
* Manage accounts, ensuring profiles are up-to-date with accurate information.

### 2.1.2 User Class: Rentees

**Characteristics:**
* Actively list products on the platform with detailed information, images, and rental terms.
* Manage availability and status of listed products, marking them as available or unavailable for rent.
* Engage in communication with potential renters, responding to inquiries, negotiating terms, and coordinating the rental process.
* Confirm transactions and initiate the rental period once terms are agreed upon.
* Ensure listed products are in good condition and ready for use during the rental period.
* Follow through with platform processes for completing transactions, including receiving payment and coordinating product pick-up or delivery.
* Manage user accounts, keeping profiles updated with accurate information.

### 2.1.3 User Class: Administrators

**Characteristics:**
* Have access to comprehensive controls, managing and monitoring all aspects of the product renting system.
* Manage user accounts, ensuring accuracy, policy compliance, and a secure user base.
* Handle and resolve issues reported by users, ensuring a seamless experience for all participants.
* Enforce platform policies, ensuring users adhere to terms of use and ethical guidelines.
* Implement and manage security measures to safeguard user data, financial transactions, and the overall integrity of the platform.
* Serve as a central communication hub.

Tailoring the system to these user classes ensures that renters and rentees experience a seamless borrowing and lending process, while administrators have the necessary tools to manage and maintain the overall functionality of the platform.

## 2.2 **User Needs**

This section of the Software Requirements Specification (SRS) articulates the specific requirements and expectations of the end-users, encompassing both sellers and buyers, within the context of the Product Renting System.
### 2.2.1 Renters
* Product Listing and Management: Renters need a user-friendly interface to efficiently list their products for rent. This includes features such as uploading product details, images, and specifying rental terms.
* Order Management: Renters require tools to manage and track rental orders, including the ability to accept, reject, or modify rental requests.
* Communication: A communication channel is essential, enabling sellers to interact with potential renters, negotiate terms, and address inquiries.
* Mobile Responsiveness: The system interface should be responsive to the renter's device.

### 2.2.2 Rentees
* Search and Discovery: Rentees should have a seamless experience discovering products through a robust search and filtering system. This includes the ability to browse, search by category, and view detailed product descriptions.
* Order Placement: The system should facilitate a straightforward process for placing rental orders, including selecting rental durations, specifying delivery preferences, and making payments securely.
* User Feedback: Rentees need the ability to provide feedback and reviews, fostering a trustworthy community and aiding future purchasing decisions.
* Mobile Responsiveness: The system interface should be responsive to the rentee's device.

### 2.2.3 General User Needs
* User Authentication and Authorization: A secure and user-friendly authentication system is crucial, ensuring that users can access and manage their accounts securely.
* Accessibility and Intuitiveness: The system should be accessible to users with varying levels of technological proficiency, offering an intuitive interface for a positive user experience.
* Notifications: Users should receive timely notifications about order status, communication updates, and other relevant information to stay informed about their transactions.


## 2.3 **Operating Environment**
### 2.3.1 **Hardware Platform**
The system is designed to run on standard computing hardware, including:
   
* Desktops: Intel Core i5 processor or equivalent, 8GB RAM, 256GB SSD or higher
* Laptops: Intel Core i3 processor or equivalent, 4GB RAM, 128GB SSD or higher
* Mobile Devices: iOS devices (iPhone 6S and above), Android devices (running Android 8.0 and above)

### 2.3.2 **Operating System and Versions**
The system is compatible with the following operating systems:
   
* Windows: Windows 10 (64-bit), Windows 11 (64-bit)
* macOS: macOS Catalina (10.15) and above
* Linux: Ubuntu 20.04 LTS and above, Fedora 33 and above
* Mobile: iOS 13 and above, Android 9.0 and above

### 2.3.3 **Software Components and Applications**
The system operates seamlessly with modern web browsers:

* Google Chrome (latest stable version)
* Mozilla Firefox (latest stable version)
* Microsoft Edge (latest stable version)
* Safari (latest stable version)

### 2.3.4 **Database Compatibility**
The system supports relational and NoSQL databases, including:

* MySQL (version 8.0)
* PostgreSQL (version 13)
* MongoDB (version 4.4)

### 2.3.5 **Interoperability**

* The system utilizes RESTful APIs and adheres to JSON data interchange standards, ensuring compatibility with third-party services and applications.

### 2.3.6 **Network Requirements**

* The system requires a stable internet connection with a minimum bandwidth of 5 Mbps for optimal performance.
* It supports both wired (Ethernet) and wireless (Wi-Fi) network connections.

### 2.3.7 **Security Considerations**

* The system employs TLS encryption (SSL certificates) for secure data transmission.
* It's compatible with industry-standard firewalls and security software to ensure data protection.

   
## 2.4 **Constraints**
### 2.4.1 **Technical Constraints:**
   * Selection of appropriate frameworks and technologies for secure payment processing and user authentication.
   * Consideration of scalability as the user base grows.

### 2.4.2 **Time Constraints:**
   * Development phases with set milestones for feature implementation and testing.
   * Launch deadline considerations based on market analysis.

### 2.4.3 **Budget Constraints:**
   * Allocation of resources for development, hosting, and potentially marketing efforts.

### 2.4.4 **Regulatory and Compliance Constraints:**
   * Compliance with data protection laws, especially regarding user information and payment details.
   * Consideration of any legal aspects related to rental agreements and liabilities.

### 2.4.5 **Resource Constraints:**
   * Availability of skilled development resources and their expertise in the required technologies.

## 2.5 **Assumptions**
The assumptions for our system are:

* Assumes that users (both renters and rentees) will actively engage with the platform, listing products, initiating transactions, and following through with the rental process.
* Assumes that both renters and rentees have a basic understanding of online platforms, allowing them to navigate and utilize the system effectively.
* Assumes that administrators have the necessary skills and authority to manage and monitor all aspects of the product renting system, ensuring a secure and compliant user base.
* Assumes that all intended users have access to the SRS and can comprehend its content effectively, fostering a unified understanding of the project.
* Assumes that the tailored information in the SRS accurately addresses the specific needs and concerns of each stakeholder group.
* Assumes that the information provided in the SRS accurately aligns with the objectives and expectations of developers, testers, project managers, stakeholders, and users.
* Assumes effective collaboration and communication among diverse stakeholders, allowing for a shared understanding of the Software Requirements Specification (SRS).
* Assumes that users, both renters and rentees, have consistent and reliable internet connectivity for seamless interaction with the Product Renting System.

---

# Chapter 3: Requirements

## 3.1 **Functional Requirements**

### 3.1.1 Register and NID (User) Verification

**Description and Priority**

This feature involves user verification, allowing access to the system after the admin has verified the NID photo and user information within 72 hours. Given its fundamental role in system access, it is of high priority. Priority components are rated as follows: benefit (8), penalty (4), cost (9), and risk (7).

**Stimulus/Response Sequences**

- User accesses the system.
- System prompts for the register form.
- User fills out the form and submits.
- System shows a **Terms and Conditions** form.
- If the User clicks on **"I Agree"**, the System passes the registration information to the admin panel.
- User waits for a maximum of 72 hours.
- If the admin approves after manually checking all the information, the system sends a verification email to the user requesting to click on the verification link.
- User clicks the link.
- System redirects the user to the login page.
- If the admin disapproves the registered user, the system will also send a link saying there is something wrong with the provided information (e.g., invalid NID, no locatable address is found, etc.).
- If the User clicks on **"I do not Agree"** in Terms and Conditions, the system will again redirect them to the register page.

**Functional Requirements**

- **REQ-1:** The system shall provide a form including fields for username, password, email, address, phone number, and NID photo.
- **REQ-2:** The NID verification process should involve the admin verifying the NID photo and user information within a specified time frame (e.g., 72 hours), TBD (To be Determined).
- **REQ-3:** The system shall provide specified criteria for the password (e.g., minimum length, inclusion of uppercase and lowercase letters, numbers, and special characters) to ensure security.
- **REQ-4:** The system shall validate that the chosen username is unique, and if a duplicate is detected, the user will be prompted to choose a different username.
- **REQ-5:** The confirmation message should include relevant details, such as a confirmation code or link, and provide instructions on the next steps.

- **REQ-6:** The system shall securely store and manage user information, including NID-related data, in compliance with data protection and privacy regulations.

- **REQ-7:** In case of unsuccessful NID verification, the system shall provide clear instructions to users on the necessary actions to rectify the issue.

### 3.1.2. **User Authentication (Login)**
**Description and Priority**

This feature involves user authentication, allowing users to log in within the system. Given its fundamental role in user interaction, it is of high priority. Priority components are rated as follows: benefit (8), penalty (3), cost (5), and risk (7).

**Stimulus/Response Sequences**

- User accesses the system.
- System prompts for login credentials.
- User enters valid credentials.
- System validates credentials and grants access.
- If credentials are invalid, the system displays an error message.

**Functional Requirements**

- **REQ-1:** The system shall provide a user interface for login, requesting a username and password.
- **REQ-2:** The system shall validate entered credentials against stored user data.
- **REQ-3:** Upon successful login, the system shall grant access to the user, providing appropriate permissions.
- **REQ-4:** If login fails, the system shall display an error message.
- **REQ-5:** The system shall encrypt and securely store user passwords.
- **REQ-6:** Users shall have the option to register for a new account.
### 3.1.3. **Review Adding Request**
**Description and Priority**

This feature involves the process of adding a product for rent by a user (renter) and the subsequent review by the admin. Given its significance in managing product listings, it is of high priority. Priority components are rated as follows: benefit (7), penalty (3), cost (8), and risk (6).

**Stimulus/Response Sequences**

- Renter accesses the system.
- System prompts for the "Add Product for Rent" form.
- Renter fills out the form and submits the product details.
- System displays a summary of the product details and requests confirmation.
- If the renter confirms, the system sends the product information to the admin panel for review.
- Admin reviews the product details within a specified time frame (e.g., 24 hours).
- If approved, the system sends a confirmation email to the renter.
- If disapproved, the system sends a notification to the user, indicating the reason for disapproval.

**Functional Requirements**

- **REQ-1:** The system shall provide an "Add Product for Rent" form, including fields for product details, images, and rental terms.
- **REQ-2:** The admin shall review the product information within a specified time frame (e.g., 24 hours), TBD (To be Determined).
- **REQ-3:** The system shall notify the user of the approval or disapproval status of the added product.
- **REQ-4:** The system shall enforce criteria for product details, images, and rental terms to ensure completeness and clarity during the review process.
- **REQ-5:** The system shall maintain a log of all product addition requests and their review statuses.
- **REQ-6:** In the case of disapproval, the admin should have the option to provide specific feedback or comments to guide the user in making necessary adjustments.
### 3.1.4. **Review Return Request**
**Description and Priority**

This feature involves the process of an admin reviewing a product return request submitted by a rentee. Given its significance in managing product returns, it is of high priority. Priority components are rated as follows: benefit (7), penalty (3), cost (8), and risk (6).

**Stimulus/Response Sequences**

- Admin accesses the system.
- System displays a list of pending product return requests.
- Admin selects a specific return request for review.
- System presents detailed information about the return request.
- Admin evaluates the information and decides to approve or disapprove the return request.
- If approved, the system verifies the initial payment made, considering both bKash or credit card and EMI methods.
- The system notifies both the renter and rentee, acknowledging the return approval and proceed with hiring delivery man.
- The system processes any necessary refunds promptly.
- If disapproved, the system sends a notification to the rentee, indicating the reason for disapproval.

**Functional Requirements**

- **REQ-1:** The system shall provide an admin interface to access and review pending product return requests.
- **REQ-2:** The admin shall be able to view detailed information about each return request.
- **REQ-3:** If approved, the system shall verify the initial payment made, considering both bKash or credit card and EMI methods.
- **REQ-4:** The system shall update the rentee, acknowledging the return approval.
- **REQ-5:** The system shall maintain a log of all product return requests and their review statuses for auditing purposes.
- **REQ-6:** In the case of disapproval, the admin should have the option to provide specific feedback or comments to guide the rentee in making necessary adjustments.
- **REQ-7:** The system shall handle the return process, including updating product availability and processing any financial transactions (e.g., refunds or additional charges).

### 3.1.5. **View Item**
**Description and Priority:**
This feature allows users (rentee) to view details of items available for rent, categorized by product types. Given its importance in user interaction, it is of high priority.

**Stimulus/Response Sequences:**
* User (rentee) accesses the system.
* System displays a catalog of available items categorized by product types (electronics, jewelry, clothing, home appliances, gadgets, books, stationaries, furniture etc.).
* User (rentee) selects a specific category or product type to view detailed information.

**Functional Requirements:**
* The system shall provide a visually appealing catalog of available items with images, descriptions, and rental details, categorized by product types.
* Each item listing shall include information such as product name, description, rental price, and availability status.
* Users (rentees) shall have the option to click on an item to view detailed information.
* The system shall display a detailed item page, including additional information, images, and user reviews if available.
* Users (rentees) shall have the option to navigate back to the catalog or perform other actions from the detailed item page.

### 3.1.6. **Search Item**
**Description and Priority:**
This feature enables users (rentees) to search for specific items within the platform, considering different product categories. Given its importance in user navigation, it is of high priority.

**Stimulus/Response Sequences:**
* User (rentee) accesses the system.
* System displays a search bar.
* User (rentee) enters search queries, including product categories.
* System provides search results based on the entered queries, categorized by product types.

**Functional Requirements:**
* The system shall provide a search functionality with a search bar prominently displayed.
* Users (rentees) shall be able to enter keywords, names, or other search criteria into the search bar, specifying product categories.
* The system shall dynamically filter and display search results as the user (rentee) types, categorized by product types.
* Search results shall include relevant items with images, descriptions, and rental details, organized by product categories.
* Users (rentees) shall have the option to click on a search result to view detailed information about the item.

### 3.1.7 **Add Items to Cart**
**Description and Priority:** 
This feature allows users (rentees) to add desired items from different product categories to their shopping cart. Given its role in the order placement process, it is of high priority.

**Stimulus/Response Sequences:**
* User (rentee) accesses the system.
* User (rentee) views an item from any product category.
* User (rentee) clicks on an "Add to Cart" button.
* System adds the selected item to the user's (rentee’s) shopping cart.

**Functional Requirements:**
* The system shall display an "Add to Cart" button on each item's detailed page.
* Users (rentees) shall have the option to add multiple items from different product categories to their cart.
* The system shall update the cart in real-time, displaying the total number of items added.
* Users (rentees) shall have the option to view and edit the contents of their cart before proceeding to checkout.
* The system shall store the user's cart contents for future sessions.

### 3.1.8. **Select Return Type**
**Description and Priority:**
This feature allows users to specify the return time for rented items during the order placement process, considering different product categories. Given its importance in the user's renting experience, it is of high priority.

**Stimulus/Response Sequences:**
* User (rentee) proceeds to the checkout process.
* System prompts the user to select a return time for each rented item, considering different product categories.

**Functional Requirements:**
* During the checkout process, the system shall prompt the user (rentee) to specify the return time for each rented item in the cart, considering different product categories.
* Users (rentees) shall have the option to choose from predefined return time intervals (e.g., 7 days, 14 days), specified for each product category.
* The system shall display the selected return time for each item in the order summary.

### 3.1.9. **Order Placement**
**Description and Priority:**
This feature involves order placement, allowing rentees to place an order containing the items that they have selected and already added to cart. Given its fundamental role in user interaction, it is of high priority. 

**Stimulus/Response Sequences:**
* The rentee clicks on the “Place your order” button.
* The system prompts for the location form and Google Maps option.
* The rentee fills up the form or chooses from the map and selects the “Go” button.
* There will be also a back button.

**Functional Requirements:**
* The system shall provide the cart containing the list of items selected and below this a “Place your order” button.
* The system shall prompt a location selection form and Google Maps option.
* After entering a valid location, the “Go” button will be enabled.
* If the rentee clicks on the back button, the system shall go to the cart page.
* If the location is not valid there will be an alert for entering a valid location.
* After clicking the Go button the system will redirect to the payment page.

### 3.1.10. **Payment**
**Description and Priority:**
This feature involves payment selection, allowing rentees to provide their payment credentials to place an order. Given its fundamental role in user interaction, it is of high priority. 

**Stimulus/Response Sequences:**
* The rentee selects an option from three: Monthly payment, Advance payment, and EMI subscription.
* Based on selection, there will be a payment form.
* The rentee needs to fill that form.
* After payment, the rentee will checkout.
* There will be corresponding back buttons.

**Functional Requirements:**
* The system will show the total cost statistics.
* Below that the system shall provide three options: Monthly payment, Advance payment, and EMI subscription.
* In monthly payment selection, the system will show a Credit Card credentials form. The rentee needs to fill those credentials.
* If credentials are all okay the Checkout button will be enabled.
* If credentials are not valid, the system will provide an alert for reentering correct credentials.
* If advance payment is selected the system will provide option for selecting bKash, Nagad, Rocket etc. Then a form for bKash/Nagad/Rocket number.
* If the rentee provides a valid number the Go button will be enabled. 
* If the rentee selects Go button then the system will be redirected to bKash/Nagad/Rocket payment section with the payment amount.
* If the payment is successful, the system will be redirected to this page and the Checkout button will be enabled.
* If the payment is not successful, system will show an alert.
* If the EMI subscription option is selected, then the system will redirected to EMI subscription page.
* If the EMI subscription returns successfully then the Checkout button will be enabled.
* If back button is selected, then the system will go to the previous page.

### 3.1.11. **EMI Subscription**
**Description and Priority:**
This feature involves EMI subscription, allowing rentees to see their selected product’s subscription rate and select an option to pay later. Given its fundamental role in user interaction, it is of high priority.

**Stimulus/Response Sequences:**
* The rentee can see the corresponding subscription rates for their products.
* The rentee can also select time interval for EMI. Based on this the amount will be changed.
* The rentee fills up a form for EMI payment and selects Go button.
* After this the rentee will checkout.
* There will be corresponding back buttons.

**Functional Requirements:**
* The system will show the subscription rate of the selected product on 7days interval.
* Below that the system shall provide 4 EMI time interval options that are: 7days, 14days, 21days, and 30days.
* If different time interval is selected the system will calculate the subscription rates based on this and will be shown.
* The system will also show the total amount for payment.
* Below that the system will provide a form form Credit Card credentials. The rentee needs to fill those credentials.
* If credentials are all okay the Go button will be enabled.
* If credentials are not valid, the system will provide an alert for reentering correct credentials.
* If the rentee selects Go button then the system will be redirected to payment page.
* If back button is selected, then the system will go to the previous page.

### 3.1.12. **Checkout**
**Description and Priority:**
This feature involves checkout, allowing rentees to checkout after successful payment. Given its fundamental role in user interaction, it is of middle priority.

**Stimulus/Response Sequences:**
* The rentee clicks on the Checkout button.

**Functional Requirements:**
* If Checkout button is enabled and the rentee clicks on that then the system will show a message popup that “Your order has been placed successfully!”
* Below that there will be a button “Go to homepage”
* If the rentee clicks on that then the system will be redirected to the homepage.


### 3.1.13. **Live Chat with the Renter**
**Description and Priority:**
This feature involves real-time communication between the renter and the user. It is of high priority.

**Stimulus/Response Sequences:**
* User initiates chat.
* System connects to the renter.
* Live chat interface opens.

**Functional Requirements:**
* Implement a chat interface accessible to the user and the renter.
* Provide real-time messaging capabilities with text, emojis, and file sharing.
* Notify users and renters about new messages and display message history.
* Enable both parties to end the chat session when desired.
* Implement a blocking/reporting feature for inappropriate behavior.

### 3.1.14. **Send a Return Request**
**Description and Priority:**
This feature enables users to initiate return requests for rented items. It is of high priority.

**Stimulus/Response Sequences:**
* User selects item for return.
* Initiates return process.

**Functional Requirements:**
* Allow users to select rented items they want to return.
* Provide a return request form with fields for reason, condition, and return date.
* Enable submission of the return request form.
* Notify the renter or admin about the return request.
* Allow cancellation of the return request if not yet approved.

### 3.1.15. **Book Delivery Man**
**Description and Priority:**
This feature allows users to request a delivery person for item pickup or drop-off. It is of high priority.

**Stimulus/Response Sequences:**
* User selects delivery service.
* Specifies pickup/drop-off location and time.

**Functional Requirements:**
* Offer options for delivery services with details (if available).
* Provide forms to input pickup/drop-off location, date, and time.
* Enable booking confirmation after providing necessary details.
* Notify both user and delivery personnel about the booking details.
* Allow users to track the status of their booked delivery.

### 3.1.16. **Add an Item**

**Description and Priority:**
This features involves enable users to add detailed item information, including name, description, and quantity, ensuring effective tracking and management. High priority for fundamental details, such as item name and quantity, to streamline inventory and enhance user understanding.

**Stimulus/Response Sequences:**

* User selects "Add Item" from the menu.
* System prompts user with a form for item details (name, description, quantity).
* User enters item details and submits.
*System validates and confirms the successful addition of the item.

**Functional Requirements:**

* The system shall feature an "Add Item" function accessible to renters.

* Upon selecting "Add Item," the system shall present a form for renters to input details, including name, description, quantity, and rental duration.

* Renters may optionally provide additional information such as category, tags, and upload images for each item.

* The system shall dynamically adjust the item form based on user selections for optional details, ensuring flexibility. 

* Renters shall specify item availability and pricing information during the item addition process.

* The system shall validate entered details and reserve the item for the specified duration upon submission.

* Successful addition of an item shall trigger an update to the inventory, reflecting the newly added item's availability.

* Upon successful addition, the system shall provide a confirmation message along with a summary of rental details.

* The system shall integrate return policy information, allowing renters to specify return conditions during item addition.

* The system shall notify renters of successful item addition,reservation details, and any relevant updates through a notification system

### 3.1.17. **Cancel Items**

**Description and Priority:**
This feature involves cancel items, allowing renters can easily cancel items for flexibility. Given it is of high priority essential for user control and inventory management. 

**Stimulus/Response Sequences:**

* Renter chooses "Cancel Item" for a reservation.

* System confirms the cancellation promptly.

* Inventory is instantly updated.
Renter receives a notification confirming

**Functionality Requirements:**

* The system shall feature a "Cancel Item" option accessible to renters.

* Upon selecting "Cancel Item," the system shall present a confirmation prompt to ensure renter intention.

* The system shall promptly update the inventory status to reflect the canceled item's availability.

* The system shall notify the renter of the successful cancellation, providing instant confirmation.

* If applicable, the system shall initiate a prompt refund process based on the cancellation.

* The system shall maintain a history log, recording details of canceled items, including date and reason (if provided by the renter).

### 3.1.18. **Re-available Items**

**Description and Priority:**
This feature involves re-available items, allowing renters easily mark items as available for rent. Given it is of high priority streamlines inventory management and enhances user control.

**Stimulus/Response Sequences:**

* Renter selects "Make Available" for a rented item.

* System promptly updates the item's availability status.

* Confirmation message signals successful re-availability.
Inventory reflects the change promptly.

* User receives a notification acknowledging the action.

**Functional Requirements:**

* The system shall provide a "Make Item Available" function accessible to renters.
* Upon selection, the system shall prompt renters to choose an item for re-availability.
* The system shall promptly update the inventory status of the selected item, marking it as available for rent.
* A confirmation message shall be displayed, informing the renter of the successful re-availability of the item.
* The system shall seamlessly integrate the re-availability feature with the rental history to maintain accurate records.
* Renters shall receive a notification confirming the successful re-availability of the item.
* The system shall ensure real-time updates in the item's availability status across the platform.
* The re-availability feature shall be accessible only for items currently not rented, preventing unintended changes.
* The system shall maintain an audit trail recording re-availability actions, including date and time.
* Optionally, the system may include a feedback mechanism for renters to provide reasons for re-availability, aiding in system improvement.
* These functional requirements define the necessary features and interactions for renters to mark items as available in a product renting system.

### 3.1.19. **Review/Rating  Items**

**Description and Priority:**
This feature involves review/rating items, allowing renters can easily provide reviews and ratings for rented items. Given it is of high priority essential for feedback collection and enhancing the renting experience.

**Stimulus/Response Sequences:**

* Renter clicks "Review/Rating" for a rented item.

* System displays a user-friendly review form.

* Renter provides a rating and feedback.

* Confirmation message indicates successful submission.

**Functional Requirements:**

* The system shall provide a "Review/Rating" function for renters to evaluate rented items.

* Upon selection, the system shall present a user-friendly review form for renters.

* The system shall allow renters to provide a numerical rating for the rented item.

* Renters shall have the ability to submit textual feedback along with the rating.

* A confirmation message shall be displayed to renters upon successful submission of the review.

* The system shall display the rating alongside the item for future renters to view.

* Renters shall be able to view the textual feedback provided by others for each item.

* The review/rating feature shall be seamlessly integrated with the item details, providing a comprehensive overview.

* The system shall maintain a history of reviews and ratings submitted by renters for each item.

* Optionally, the system may include a moderation mechanism to manage inappropriate or irrelevant reviews.



## 3.2 **Non-Functional Requirements**

### 3.2.1 **Performance Requirements**

- **Response Time:** The system should respond to user actions within 2 seconds under normal operating conditions to ensure a responsive user experience.
  
- **Scalability:** The system must be scalable to handle a 20% increase in concurrent users during peak times without significant degradation in performance.

### 3.2.2 **Safety Requirements**

- **User Data Protection:** The system must implement robust measures to ensure the confidentiality and integrity of user data to prevent unauthorized access or data breaches.
    
- **Transaction Integrity:** In the event of a system failure or interruption, the system should have mechanisms in place to recover and maintain the integrity of ongoing transactions.

### 3.2.3 **Security Requirements**

- **User Authentication:** Users must undergo secure authentication processes, including multi-factor authentication, to ensure the security of user accounts.
    
- **Data Encryption:** All sensitive user data, including personal information and financial transactions, must be encrypted during transmission and storage.

### 3.2.4 **Software Quality Attributes**

- **Usability:** The system should provide an intuitive and user-friendly interface, with at least a 90% satisfaction rate in user feedback surveys.
    
- **Reliability:** The system should have a 99.99% uptime, ensuring reliable access for users at all times.

### 3.2.5 **Business Rules**

- **Rental Eligibility:** Only registered users with approved NID verification are eligible to rent products through the system.
    
- **Return Process:** The system must enforce a standardized process for product returns, including admin approval and confirmation to ensure consistency and accountability.

