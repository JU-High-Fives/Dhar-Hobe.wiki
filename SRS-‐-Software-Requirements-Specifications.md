# Dhar Hobe - A Bangladeshi Renting System

*Created by `IA` `SB` `JF` `AA` `FR`*

*December 2023*

# Chapter 1: Introduction

## 1.1 **Purpose**
This document is about the software requirements for “Dhar hobe”, a Bangladeshi Online Product Renting System, version 1.0. In our system, individuals have the option to both request the borrowing of categorized products for a specified period and lend out their own items. The system proves mutually beneficial for both parties, as the renter gains income while the rentee saves money by opting for temporary product use instead of purchasing it outright. The mission of this system is to help people and businesses make the most of their stuff, reduce environmental impact by shared consumption, and build a collaborative community that believes in access over ownership. This document aims to give a complete overview of what's needed for the entire product renting system. It outlines the features, performance expectations, limits, and connections necessary for developing, implementing, and maintaining the product renting software. More importantly, it covers the whole system and not just specific parts.

   ### 1.1.1 **Subsection example**

    Content for subsection example goes here.

   ### 1.1.2 **Subsection example2**

    Content for subsection example2 goes here.

## 1.2 **Intended Audience**

Target Audience:
The Software Requirements Specification is designed to cater to a diverse audience involved in the development and utilization of the Product Renting System. The primary stakeholders include software administrators responsible for system management, business analysts (BAs) tasked with understanding and defining business requirements, project managers (PMs) overseeing the development process, developers engaged in coding and implementation, QA/QC engineers ensuring product quality, and end-users comprising both sellers and buyers interacting with the rental platform.
Additionally, the document addresses the needs of marketing staff responsible for promoting the product renting system, testers responsible for validating system functionality, and potential investors interested in gaining insights into the project's scope and requirements. By considering this comprehensive audience, the Software Requirements Specification aims to effectively communicate the essential details to ensure a shared understanding and successful development of the Product Renting System.
<ol>
<li>Administrators of the Software:</li>
<ul>
<li>These individuals are responsible for managing and maintaining the overall software infrastructure.</li>
<li>They will use the SRS to understand system requirements, deployment considerations, and potential administrative tasks associated with the Product Renting System.</li>
</ul>
<li>Business Analysts (BAs):</li>
<ul>
<li>BAs play a crucial role in understanding business needs and translating them into functional requirements.</li>
<li>The SRS provides detailed information about the business logic, user interactions, and functional specifications, aiding BAs in their analysis and documentation.</li>
</ul>
<li>Project Managers (PMs):</li>
<ul>
<li>PMs oversee the development process, ensuring that it aligns with business goals and is completed within the specified constraints.</li>
<li>The SRS serves as a foundational document for project planning, providing insights into project scope, timelines, and resource requirements.</li>
</ul>
<li>Developers:</li>
<ul>
<li>Developers are involved in the actual coding and implementation of the Product Renting System.</li>
<li>The SRS outlines technical specifications, system architecture, and data flow, guiding developers in building the system according to the defined requirements.</li>
</ul>
<li>QA/QC Engineers:</li>
<ul>
<li>Quality assurance and quality control engineers focus on ensuring the reliability and performance of the system.</li>
<li>The SRS provides a basis for developing test cases and validating that the implemented system meets the specified quality standards.</li>
</ul>
<li>Users (Sellers and Buyers):</li>
<ul>
<li>End-users, including both sellers and buyers, are the individuals who interact directly with the Product Renting System.</li>
<li>The SRS communicates the expected user experience, features, and functionalities, helping users understand how to navigate and utilize the system effectively.</li>
</ul>
<li>Marketing Staff:</li>
<ul>
<li>Marketing teams are involved in promoting the Product Renting System to potential users.</li>
<li>The SRS includes information about the system's unique selling points and features, aiding marketing staff in crafting compelling messages for promotion.</li>
</ul>
<li>Testers:</li>
<ul>
<li>Testers are responsible for executing test cases to identify and resolve any issues in the system.</li>
<li>The SRS provides the foundation for developing comprehensive test plans, ensuring thorough testing of the system's functionalities.</li>
</ul>
<li>Investors:</li>
<ul>
<li>Investors are interested in understanding the project's scope, potential returns, and associated risks.</li>
<li>The SRS offers a comprehensive overview of the Product Renting System, helping investors make informed decisions about supporting the project.</li>
</ul>
</ol>
By tailoring information to each group's specific needs, the SRS aims to foster a shared understanding among the diverse stakeholders involved in the development and utilization of the Product Renting System.


## 1.3 **Intended Use**
   The intended audience of our SRS has been declared in the previous section. In this section, we will discuss how they can use the SRS for better understanding.
   
   ### 1.3.1 **Developers**
    * Developers refer to the SRS to understand required functionalities, user interactions, and constraints to guide the development process. 
    * They use the provided functional requirements to build the system features and ensure compliance with specified constraints.
   
   ### 1.3.2 **Testers**
    * Testers utilize the SRS to create test scenarios, validate expected system behaviors.
    * They ensure that the system meets the specified functional and non-functional requirements.
  
   ### 1.3.3 **Project Managers**
    * Project managers use the SRS to understand the scope of the project, user needs, and constraints. 
    * They ensure that the project aligns with user expectations and oversee that the development process meets the specified requirements.
   
   ### 1.3.4 **Stakeholders (Leadership, Sales, Marketing)**
    * Stakeholders refer to the SRS to understand the product scope, target user classes, and characteristics.
   
   ### 1.3.5 **Users (Renters and Rentees)**
    * For users (renters and rentees), their interaction with the system primarily occurs through the functional requirements.


## 1.4 **Product Scope**

    Content for Product Scope goes here.

## 1.5 **Risk Definition**

    Content for Risk Definition goes here.

---

# Chapter 2: Overall Description

## 2.1 **User Classes and Characteristics**

   In this product renting system, user classes can be distinguished to cater to the specific roles and needs of renters, rentees, and administrators:


## User Class: Renters

**Characteristics:**
- Actively browse the platform to explore products.
- Engage in the selection process, evaluating various products.
- Initiate transactions by requesting to borrow specific products, starting the interaction with product owners.
- Communicate to clarify product details, negotiate terms, and coordinate the borrowing process.
- Manage accounts, ensuring profiles are up-to-date with accurate information.



## User Class: Rentees

**Characteristics:**
- Actively list products on the platform with detailed information, images, and rental terms.
- Manage availability and status of listed products, marking them as available or unavailable for rent.
- Engage in communication with potential renters, responding to inquiries, negotiating terms, and coordinating the rental process.
- Confirm transactions and initiate the rental period once terms are agreed upon.
- Ensure listed products are in good condition and ready for use during the rental period.
- Follow through with platform processes for completing transactions, including receiving payment and coordinating product pick-up or delivery.
- Manage user accounts, keeping profiles updated with accurate information.

---

## User Class: Administrators

**Characteristics:**
- Have access to comprehensive controls, managing and monitoring all aspects of the product renting system.
- Manage user accounts, ensuring accuracy, policy compliance, and a secure user base.
- Handle and resolve issues reported by users, ensuring a seamless experience for all participants.
- Enforce platform policies, ensuring users adhere to terms of use and ethical guidelines.
- Implement and manage security measures to safeguard user data, financial transactions, and the overall integrity of the platform.
- Serve as a central communication hub.

---

Tailoring the system to these user classes ensures that renters and rentees experience a seamless borrowing and lending process, while administrators have the necessary tools to manage and maintain the overall functionality of the platform.


Feel free to adjust the formatting based on your specific requirements or preferences!


## 2.2 **User Needs**

This section of the Software Requirements Specification (SRS) articulates the specific requirements and expectations of the end-users, encompassing both sellers and buyers, within the context of the Product Renting System.
<ol>
<li>Sellers:</li>
<ul>
<li>Product Listing and Management: Sellers need a user-friendly interface to efficiently list their products for rent. This includes features such as uploading product details, images, and specifying rental terms.</li>
<li>Order Management: Sellers require tools to manage and track rental orders, including the ability to accept, reject, or modify rental requests.</li>
<li>Communication: A communication channel is essential, enabling sellers to interact with potential renters, negotiate terms, and address inquiries.</li>
</ul>
<li>Buyers:</li>
<ul>
<li>Search and Discovery: Buyers should have a seamless experience discovering products through a robust search and filtering system. This includes the ability to browse, search by category, and view detailed product descriptions.</li>
<li>Order Placement: The system should facilitate a straightforward process for placing rental orders, including selecting rental durations, specifying delivery preferences, and making payments securely.</li>
<li>User Feedback: Buyers need the ability to provide feedback and reviews, fostering a trustworthy community and aiding future purchasing decisions.</li>
</ul>
<li>General User Needs:</li>
<ul>
<li>User Authentication and Authorization: A secure and user-friendly authentication system is crucial, ensuring that users can access and manage their accounts securely.</li>
<li>Accessibility and Intuitiveness: The system should be accessible to users with varying levels of technological proficiency, offering an intuitive interface for a positive user experience.</li>
<li>Notifications: Users should receive timely notifications about order status, communication updates, and other relevant information to stay informed about their transactions.</li>
</ul>
<li>Mobile Responsiveness:</li>
<ul>
<li>The system should be responsive across various devices, particularly on mobile platforms, to accommodate users who prefer accessing the platform through smartphones and tablets.</li>
</ul>
<li>Privacy and Security:</li>
<ul>
<li>Robust security measures are imperative to safeguard user data, financial transactions, and ensure the overall privacy of users interacting with the Product Renting System.</li>
</ul>
</ol>
By comprehensively addressing the diverse needs of both sellers and buyers, this section serves as a blueprint for the development team to create a user-centric and feature-rich Product Renting System. This section ensures that the final system aligns closely with the expectations of its end-users, resulting in a more satisfying and effective platform.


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

    Content for Constraints goes here.

## 2.5 **Assumptions**

    Content for Assumptions goes here.

---

# Chapter 3: Requirements

## 3.1 **Functional Requirements**

    Content for Functional Requirements goes here.

## 3.2 **Non-Functional Requirements**

    Content for Non-Functional Requirements goes here.
