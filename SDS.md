# SDS

## 1. Introduction & Capabilities

This document use us as a preparation for the implementation of the project and clearing the expectations of the client for what will be in the site.
According to the costumer's demands that we will learn from this document, we will be able to know how to design the site in the most convenient way and in the best way for the costumer.

|Capability| Description | 
|----------|-------------|
|Log in | There are 3 types of registered users online:<br/>1. Little business owner – the user can add publications to his business and sign up to sales fairs, must be registered.<br/>2. Fairs Sales organizer - must be registered to be able to post sales fairs.<br/>3. Client \ consumer - to give feedback to the businesses, get email updates on small businesses \ fairs, must be registered.<br/>*** Not registered user can only view information on the site, nothing beyond *** |
|Publication of a product to the business |Each business can publish its new product and information on the product, all site users can view them.|
|Publication of sales Fair | All sales fairs organizers can publish sales fairs they organize and details about the fair that users of the site can see.|
|Registration to a fair Sale|Every small business can sign up to the fair sale from the events list.|
|Publication of feedback to the business|Site users can give feedback to the business they know, so that everyone can watch the feedbacks on the small businesses.|
|Contact the organizers of trade fairs for businesses|Sales fairs organizers can contact small businesses directly via the website.|

## [2. Deployment Diagrams] (https://github.com/racheliel/My-little-business/wiki/Deployment-Diagrams)
One UML diagram that describes the physical components such as Getting ready for our product and the type of interfaces between them.
## [3.CRC Cards & Class Diagrams] (https://github.com/racheliel/My-little-business/wiki/CRC-Cards-&-Class-Diagrams)
CRC cards for main departments have identified your product, each list of responsibilities and relationships between them. Also a UML diagram showing the main links between departments.
## [4.Sequence Diagrams] (https://github.com/racheliel/My-little-business/wiki/Sequence-Diagrams)
Sequence diagram showing the interaction between different parts of the system while performing certain functionality.
## [5. Persistence] (https://github.com/racheliel/My-little-business/wiki/Persistence)
Description of how the data are stored in the system, the files will be created and what will be their structure.
## 6.  Non Functional Requests

Scalability: can be improved in accordance with the audit.
Security and Permissions: sales fairs organizers can add fairs update, and delete only what is his own creation, a business owner can update its home page only, a client can only receive data and send his email to the business owner to get information from him.
Compatibility: You can use any type of browsers.
Easy to use: a simple interface that can be understood quickly.

## 7. Risks Management

|Risk| Level of effect| Probability|Avoidance|
|----------|-------------|-------------|-------------|
| The customer doesn't figure how to use the system| High risk|Possible | Simple interface and instruction manuals|
|Unstable web service|Low|Possible||
|Lack of cooperation on the part of business owners|High risk|Possible|We will have to interface be easy to post business owners themselves|
|Lack of cooperation on the part of the organizers of the events Sales|High risk|Possible |We want interface that is easy sales fairs organizers it easy to publish information|