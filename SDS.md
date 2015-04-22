# SDS

## 1. Introduction & Capabilities

This document is a preparation for the project implementation, clearing client's website expectations.
According to the costumer's needs and demands found in this SDS, we will have idea about the best and convenient design pattern which fulfill these needs.

|Capability| Description | Risk Level if not implemented|
|----------|-------------|-------------|
|Log in | There are 3 types of registered users online:<br/>1. Little business owner – has permission adding publications to his business page and signing-up to sales fairs, must be registered.<br/>2. Fairs Sales organizer - posts sales fairs, must be registered .<br/>3. Client \ consumer - in order feedbacking businesses, getting email updates on either small businesses or fairs, must he be registered.<br/>*** guests may only view open information on website, nothing beyond *** |critical|
| Business product publication |Each business may publish its new product with it's information, all website users has permission to see them.|critical|
| Fair-Sales publication | All sales fairs organizers may publish sales fairs they organize and their details, all website users has permission to see them.|critical|
| Fair-Sales registration|Every small business may sign up to a fair sale from the events list.|critical|
|Business feedback publication |Registered users may feedback a business they know, so that everyone can gather feedbacks on the small businesses.|Medium|
|Contacting fair organizers to businesses|Sales fairs organizers can contact small businesses directly via the website.|low|

## [2. Deployment Diagrams] (https://github.com/racheliel/My-little-business/wiki/Deployment-Diagrams)
One UML diagram that describes the physical components such as Getting ready for our product and the type of interfaces between them.
## [3.CRC Cards & Class Diagrams] (https://github.com/racheliel/My-little-business/wiki/CRC-Cards-&-Class-Diagrams)
CRC cards for main departments have identified your product, each list of responsibilities and relationships between them. Also a UML diagram showing the main links between departments.
## [4.Sequence Diagrams] (https://github.com/racheliel/My-little-business/wiki/Sequence-Diagrams)
Sequence diagram showing the interaction between different parts of the system while performing certain functionality.
## [5. Persistence] (https://github.com/racheliel/My-little-business/wiki/Persistence)
Description of how the data are stored in the system, the files will be created and what will be their structure.
## 6.  Non Functional Requests

Scalability: can be improved in accordance with the audit.<br/>
Security and Permissions: sales fairs organizers can add fairs update, and delete only what is his own creation, a business owner permitted updating its home page only, a client is permitted receiving data and contacting business owner.<br/>
Compatibility: You can use any type of browsers.<br/>
Easy to use: a simple interface that can be understood quickly.

## 7. Risks Management

|Risk| Level of effect| Probability|Avoidance|
|----------|-------------|-------------|-------------|
| The customer doesn't figure how to use the system| High risk|Possible | Simple interface and instruction manuals|
|Unstable web service|Low|Possible||
|Lack of cooperation on the part of business owners|High risk|Possible|We will have to interface be easy to post business owners themselves|
|Lack of cooperation on the part of the organizers of the events Sales|High risk|Possible |We want interface that is easy sales fairs organizers it easy to publish information|

## 8. Product Documentation

**Login**

There are three registering types: 
As an organizer, a business owner and a registered user.

**Manage Sales Fair** – _Fair-Sales organizer_.

•	Add-Remove event.
•	Gather interested businesses details.   

**Manage Business Page** – _Business owner_.

•	Edit business information.
•	Manage products.
•	View and share feedbacks.

**Manage business subscriptions** – _Registered User_ 

•	Edit my subscriptions.
•	Edit contact information.