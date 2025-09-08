
## 1. Working Team

|            **Name**            |        **GitHub**       |    **Role (Sprint 1)**   |   **Role (Sprint 2)**    |
|--------------------------------|-------------------------|--------------------------|--------------------------|
| **Sebastian Salazar Henao**    | @salazar1022            | Scrum Master / Developer | Developer                |
| **Simon Mazo Gomez**           | @smg4315                | Developer                | Developer                |
| **Andres Felipe Velez Alvarez**| @andresvelez31          | Developer                | Developer                |
| **Sara Hurtado**               | @shurtadom3             | Developer                | Scrum Master/ Developer  |


## 2. Product Vision Board

<img width="836" height="809" alt="Screenshot 2025-07-28 at 12 27 51 PM" src="https://github.com/user-attachments/assets/c765d2c0-3517-4615-8c4f-c2cc13b43ed8" />

**The technic used for prioritize the requirements was MoSCoW**


## 3. Requirements Priorization

| ID   | Functionality / Characteristic                                | Priority |
|------|---------------------------------------------------------------|----------|
| FR1  | User Login.                                                   | Should   |
| FR2  | Cuatomer View.                                                | Could    |
| FR3  | Post Information.                                             | Could    |
| FR4  | Update Users.                                                 | Must     |
| FR5  | Delete Users.                                                 | Must     |
| FR6  | Create Users.                                                 | Must     |
| FR7  | Delete information off the announcement section.              | Could    |
| FR8  | Display user's information.                                   | Must     |
| FR9  | Data Dashboard.                                               | Should   |
| FR10 | Contact Through WhatsApp.                                     | Could    |
| FR11 | About Us Section.                                             | Could    |
| FR12 | Export Data.                                                  | Should   |
| FR13 | User Role Management.                                         | Could    |
| FR14 | Create Payment.                                               | Must     |
| FR15 | Update Payment.                                               | Must     |
| FR16 | Delete Payment.                                               | Must     |
| FR17 | View Payments.                                                | Must     |
| FR18 | Incorrect Credential Message.                                 | Should   |
| FR19 | Recover Password.                                             | Must     |
| FR20 | Log Out.                                                      | Could    |


## 4. Functional Requirements

| ID   | Requirement | Priority |
|------|---------------------------------------------------------------|----------|
| FR1  | The system shall display a login in page to complete the users authentication within 5 seconds under normal conditions. | Should   |                             
| FR2  | The system could display general CEFUSA's Information for its users with a maximum charging time of 3 seconds. | Could    |
| FR3  | The system could provide administrators with the ability to post CEFUSA's general information (tournaments, match days, etc) with a maximum uploading time of 4 seconds.| Could    |
| FR4  | The system shall provide administrators with the ability to update users information (name, ID, phone number, email, birth date, address, etc.) with a maximum charging time of 3 seconds. | Must     |
| FR5  | The system shall provide administrators with the ability to delete Users (a full register) within 3 seconds. | Must     |
| FR6  | The system shall provide administrators with the ability to create a new user (name, ID, phone number, email, birth date, address, etc) within 3 seconds. | Must     |
| FR7  | THE SYSTEM COULD PROVIDE administrators WITH THE ABILITY TO delete THE content posted by themselves (news, blogs, tournaments, etc.) WITHIN 5 seconds. | Could    |
| FR8  | The system shall display users information (name, ID, phone number, email, birth date, address, etc) depending on advanced criteria (filters) within 3 seconds.| Must     |
| FR9  | IF the admin request a data dashboard THEN The system SHOULD PROVIDE admins WITH THE ABILITY TO see a detailed and graphic dashboard with the payments, attendace and perfomance information within 5 seconds. | Should   |
| FR10 | The system COULD BE ABLE TO let users contact support TOWARDS WhatsApp hyperlink in a logo that redirects them to the WhatsApp chat with support within 10 seconds. | Could    |
| FR11 | THE SYSTEM COULD DISPLAY an “About Us” section WITH information about who we are, mission, vision, and quality policies of CEFUSA WITHIN 3 seconds. | Could    |
| FR12 | IF the administrators request the export data feature THEN THE SYSTEM COULD BE ABLE TO EXPORT downloadable information (tables, dataview) IN PDF or CSV format BASED ON the administrator’s selection WITHIN 10 seconds. | Should   |
| FR13 | After a user is successfully authenticated the system should assign a role-based permission set to the user, where administrators shall be able to perfom all CRUD operations, and teachers shall be able to access user information in read-only mode within 1 second of login. | Could    |
| FR14 | The system shall provide administrators with the ability to create a new payment (ID, amount, date, kind of account, account, payment objec) related with a user within 3 seconds. | Must     |
| FR15 | The system shall provide administrators with the ability to update payment information (ID, amount, date, kind of account, account, payment object) with a maximum charging time of 3 seconds. | Must     |
| FR16 | The system shall provide admins with the ability to delete payments (a full register) within 3 seconds. | Must     |
| FR17 | The system shall display payments information (ID, amount, date, kind of account, account, payment object) depending on advanced criteria (filters) within 3 seconds. | Must     |
| FR18 | If a user enters incorrect credentials during the login then the Cefusa system should display an authentication error message within 2 seconds.| Should   |
| FR19 | IF the user presses the “Forgot your password?” link in the login page THEN THE SYSTEM SHOULD BE ABLE TO SEND the current password TOWARDS the user’s email WITHIN 1 minute. | Must     |
| FR20 | The system could provide users with the ability to log out the web application within 2 seconds. | Could    |

## 5. Elevator Pitch
Imagine losing  300 records from an Excel database. This is the reality many companies face—and it’s the risk CEFUSA Corporation currently encounters with its manual system: slow, error-prone, and insecure. But don’t worry—Team Cefusa Digital has the solution: a powerful web application that automates processes, streamlines information management, and delivers faster, safer, and more accessible operations. The result? Improved performance, fewer errors, and greater accessibility, empowering the business to focus on growth instead of drowning in paperwork.

## 6. Deployment Diagram

<img width="1297" height="491" alt="DeploymentDiagram" src="https://github.com/user-attachments/assets/244688d7-9c3a-42d1-ac32-b4f59dc09076" />


## 7. Components Diagram

![Component Diagram](https://github.com/user-attachments/assets/5554942d-8200-4038-8af7-8c5ef7468f1d)

### Description of the Component Diagram

This is a brief description of each component of the web application that we are developing:

- **user:** First of all, this user application lists CEFUSA players and their guardians with specific details (name, id, etc.). Secondly, user component allows you to search users (players and guardians) by name, identification, city, email, school, etc. Thirdly and finally, this component implements an users CRUD (create, delete, edit).

- **core:** This component implements the Home Page, About Page, and the Administrators Log in.

- **payment:** This user application lists CEFUSA payments with specific details (date, responsible, amount, id, etc.). Secondly, payment component allows you to search payments by date, id, responsible, etc. Finally, this component implements a payments CRUD (create, delete, edit).

- **dashboard:** This component implements a dashboard to show some general statistics about users and payments by graphics (income, outcome, number of players, etc.).

## 8. Data Model

<img width="1035" height="735" alt="image" src="https://github.com/user-attachments/assets/59e04e80-1a28-4a98-95f0-82cd9e1bae48" />


**[Go back to main page](Home)**