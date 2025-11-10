# Table of Contents
* [1. Project Requirements](#Requirements)
* [2. System Design](#Architecture)
     * [2.1. Deployment view](#DD)
     * [2.2. Implementación view](#CD)
     * [2.3 Data Model](#DM)
* [3. Usability analysis](#branding)
* [4. Repository](#Repository)
* [5. Video](#Video)
* [6. Project management](#PM) 
     * [6.1. Backlog](#B)
     * [6.2. Weekly Meeting](#WM)
     * [6.3 Restrospective](#R)

# <a id="Requirements"> 1. Project Requirements </a>

|    **Requirement Identifier**      | **Requirement Description**| **Developed(YES/NO)**| **Sprint** | 
|---------|-------------|----------|-----------|
| **FR01** | The system shall prompt the user with a login page to complete authentication within 5 seconds under normal conditions. | YES  | 2 |
| **FR02** | The system could display general CEFUSA's Information (tournaments, match day, social media, contact, photos, etc.) for it's users with a maximum charging time of 3 seconds. | YES | 3 |
| **FR03** | The system could provide administrators with the ability to post CEFUSA's general information (tournaments, match days, etc) in the home page with a maximum uploading time of 4 seconds. | YES | 4 |
| **FR04** | The system shall provide administrators with the ability to update users information (first_name, last_name, doc_type, identification, birth_date, address, illness, emergency_phone, emergency_contact, health_center, health_insurance, etc...) with a maximum charging time of 3 seconds. | YES | 1 |
| **FR05** | The system shall provide administrators with the ability to delete Users (a full register) within 3 seconds. | YES | 2 |
| **FR06** | The system shall provide administrators with the ability to create a new player (first_name, last_name, doc_type, identification, birth_date, address, illness, emergency_phone, emergency_contact, health_center, health_insurance, etc...) within 3 seconds. | YES | 1 |
| **FR07** | The system could provide administrators with the ability to delete the content posted by themselves (news, blogs, tournaments, etc.) in the home page within 5 seconds. | YES | 4 |
| **FR08** | The system shall display player information (first_name, last_name, doc_type, identification, city, user_type) depending on simple criteria (filters) complying with the "habeas data" Colombian-law. | YES | 1 |
| **FR09** | If the administrator requests a data dashboard, then the system should display a detailed and graphical dashboard showing payments and players information filtered according to the administrator’s selected criteria, within 5 seconds. | YES | 2 |
| **FR10** | The system could be able to let users contact support towards WhatsApp hyperlink in a logo that redirects them to the WhatsApp chat with support within 10 seconds. | YES | 4 |
| **FR11** | The system could display an “About Us” section with information about who we are, mission, vision, and quality policies of CEFUSA within 3 seconds. | YES | 4 |
| **FR12** | If the administrators request the export data feature then the system could be able to export downloadable information (tables, dataview) IN PDF or .xlsx format based on the administrator’s selection within 10 seconds. | YES | 3 |
| **FR13** | After a user is successfully authenticated, the system should assign the appropriate role-based permission set. If the user is an administrator, they will be able to perform all CRUD operations. If the user is a teacher, they will have read-only access to user information. The role-based permissions must be applied within 4 seconds of login. | YES | 3 |
| **FR14** | - The system shall provide administrators with the ability to create a new payment (date, description, branch, reference_1, reference_2, player_name, reason, sales_invoice, receipt, comment) related with a Guardian within 3 seconds. | YES | 1 |
| **FR15** | The system shall provide administrators with the ability to update payment information (ID, amount, date, kind of account, 16 - account, payment object) with a maximum charging time of 3 seconds. | YES | 1 |
| **FR16** | The system shall provide admins with the ability to delete payments (a full register) within 3 seconds. | YES | 2 |
| **FR17** |The system shall display payments information (ID, amount, date, kind of account, account, payment object) depending on advanced criteria (filters) within 3 seconds. | YES | 1 |
| **FR18** | If a user enters incorrect credentials during the login then the Cefusa system should display an authentication error message within 2 seconds. | YES | 3 |
| **FR19** | If the user presses the “Forgot your password?” link in the login page then the system should be able to send the current password towards the user’s email within 1 minute. | YES | 3 |
| **FR20** | If a user is already logged in then The system could provide users with the ability to log out the web application within 2 seconds. | YES | 4 |
| **FR21** | The system shall provide administrators with the ability to create a new Guardian (first_name, last_name, doc_type, identification, birth_date, address, city, email, phone, regime_type, etc...) within 3 seconds. | YES | 1 |
| **FR22** | The system shall provide administrators with the ability to update guardian information (first_name, last_name, doc_type, identification, birth_date, address, city, email, phone, regime_type, etc...) with a maximum charging time of 3 seconds.  | YES | 1 |
| **FR23** | The system shall display player information (first_name, last_name, doc_type, identification, city, user_type) depending on simple criteria (filters) complying with the "habeas data" Colombian-law | YES | 1 |
| **FR24** | The system shall display player information (first_name, last_name, doc_type, identification, city, school, training_shift, age, illness ENUM "yes" "no" ) depending on advanced criteria (filters) complying with the "habeas data" Colombian-law. | YES | 1 |
| **FR25** | The system shall display player information (first_name, last_name, doc_type, identification, city, email, regime_type ) depending on advanced criteria (filters) complying with the "habeas data" Colombian-law. | YES | 1 |


# <a id="Architecture"> 2. System Design </a>

## <a id="DD"> 2.1. Deployment view </a>

<img alt="UML Deployment Diagram_ CEFUSA (2)" src="https://github.com/user-attachments/assets/276a76a0-02ab-473a-9916-6ffe1d80694c" />

### **Brief description (Updated).**
- Users on PC (Windows, Linux, macOS) or mobile devices (Android, iOS) access the CEFUSA app via HTTP using a browser.
- The Django project runs on a server (Windows, Linux, macOS).
- OS tools: **Python 3.12**, **pip**, **Git**. -> * in the diagram represents: On MacOS is pip3
- Project dependencies from `requirements.txt` : **Django**, **Plotly**, **Pandas**. 
    
  >   The **Only** change made from the older version are the libraries:
    
    The new libraries are: 
    * **reportlab**
    * **kaleido**
    * **matplotlib**
    * **Pillow**
    * **openpyxl**


- Apps: **Payment**, **Dashboard**, **Core**, **User**.
- DB: **SQLite3** with entities Payment, Player, Guardian.
External over HTTP: **Bootstrap Server** (UI).

## <a id="CD"> 2.2. Implementación view </a>


### Description of the Component Diagram (Updated)

<img alt="Diagrama de Componentes" src="https://github.com/user-attachments/assets/5344e8c5-d675-4dcf-a869-0905583d9259" />


This is a brief description of each component of the web application that we are developing:

- **user:** First of all, this user application lists CEFUSA players and their guardians with specific details (name, id, etc.). Secondly, user component allows you to search users (players and guardians) by name, identification, city, email, school, etc. Thirdly and finally, this component implements an users CRUD (create, delete, edit).

- **core:** This component implements the Home Page, About Page, and the Administrators Log in and Log out.

- **payment:** This user application lists CEFUSA payments with specific details (date, responsible, amount, id, etc.). Secondly, payment component allows you to search payments by date, id, responsible, etc. Finally, this component implements a payments CRUD (create, delete, edit).

- **dashboard:** This component implements a dashboard to show some general statistics about users and payments by graphics (income, outcome, number of players, etc.).

## <a id="DM"> 2.3 Data Model </a>
<img alt="image" src="https://github.com/user-attachments/assets/05869d00-439f-4daa-bdec-2a2a664e14ff" />

Note: the implementation of the requirements for 4rd sprint didn't changed the Data Model. that's why it stills the same as sprint 2 and 3.

# <a id="branding"> 3. Usability analysis </a>
| **Who view the app**| **Comment/Observation**                      | **Posible improvement action** | **Improvement Implementation (YES/NO)** | 
|---------------------------------|---------------------------------|---------------------------------|---------------------------|
| Luz Mary Metaute |  The landing page should automatically adapt to different screen sizes and device types. | Implement responsive design using CSS media queries or a responsive framework , Bootstrap or Tailwind). | NO | 
| Luz Mary Metaute |The admin who manages the database should not be able to view user IDs or payment IDs. | Hide the visualization of user and payment IDs for admins through interface restrictions. | YES | 
| Jhon Fredy Hurtado | Ensure consistent formatting across the interface.For example,  the date format shown in the payment search must be the same as the format used in the database view.| Standardize all formats (dates, numbers, text) across the entire system to ensure consistency. | YES | 


# <a id="Repository"> 4. Repository </a>

Here you will be able to see:
- commits from each member.
- requirements.txt file.
- README update with instructions about how tu run the web application.

https://github.com/AndresVelez31/CEFUSA.git

# <a id="Video"> 4. Video </a>
[Derivable 3 Video](https://youtu.be/pnz8hUAPrvE?si=lcFXOxmjNVNIEVYv)

# <a id= "PM"> 6. Project management </a>

## <a id="B"> 6.1. Backlog </a>
[CEFUSA's backlog](https://github.com/users/AndresVelez31/projects/2)
## <a id="WM"> 6.2. Weekly meetings </a>
[In this link](https://github.com/AndresVelez31/CEFUSA/wiki/Weeklys)
## <a id="R"> 6.2. Retrospective </a>
[In this link](https://github.com/AndresVelez31/CEFUSA/wiki/Retrospectives)

[CEFUSA Project Management](https://github.com/AndresVelez31/CEFUSA/wiki)

**[Go back to main page](Home)**