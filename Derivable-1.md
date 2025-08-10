# Table of Contents
* [1. Introduction](#Introduction)
     * [1.1. Product perspective](#ProductPer)
     * [1.2. Product functions](#ProductFunc)
     * [1.3. User characteristics](#UserCha)
     * [1.4. Limitations](#Lim)
* [2. References](#Ref)
* [3. Specific requirements](#SR)
     * [3.1. Functions](#func)
     * [3.2. Usability requirements](#UR)
     * [3.3. Logical database requirements](#LDR)
     * [3.4. Constraints](#constr)
* [4. Video](#video)
* [5. Project management](#PM)


# <a id="Introduction"> 1. Introduction </a>

## <a id="ProductPer"> 1.1. Product perspective </a>

The system to be developed is an independent web application aimed at the digital transformation of the administrative processes of the CEFUSA Football Corporation. Currently, the institution manages its information through Excel spreadsheets and informal channels, which generates problems in traceability, human errors, and lack of timely access to data.

This program seeks to centralize and digitize the management of data related to **users, payments, institutional news, and informational content**, thereby improving operational efficiency and the experience of all users involved, both administrators and clients. 

The system will be developed using:
- **BackEnd:** Django 5 framework (Python), which offers a robust, secure, and scalable architecture.
- **frontend design:** will be implemented using Bootstrap 5, ensuring a modern and responsive user experience across various devices. 
- **database:** will be SQLite, due to its ease of integration and lightweight structure, although the system design allows for migration to a more robust solution in later stages if the user base and data volume grow significantly. 
- **External services:** OpenAI (chatGPT) for smarter recommendations and automatization.  

## <a id="ProductFunc"> 1.2. Product functions </a>
The system will support the operational, administrative, and informational processes of the CEFUSA Football Corporation through a centralized web platform. 

Core functionalities include:
- Management of **user's information**.
- Role-based data access control (administrator, coach, and public user).
- Management of **payment's information**.
- Dashboards generation to visualize key performance indicators.
- Export relevant data to support decision-making processes.
- Blog-Posting feature to show dynamic content of the business like news, tournaments, and blog posts, along with static institutional content (mission, vision, quality policies). 
- Contact feature via WhatsApp to facilitate communication with the institution. 

## <a id = "UserCha"> 1.3. User characteristics </a>
The intended users of the CEFUSA Football Corporation web application include a diverse group of latin stakeholders involved in the club’s administrative and sporting activities. The main user groups are: 

1. **Administrative Staff** – Responsible for managing players and payments records but also the business content publication. They have Familiarity with office productivity tools (Excel, Word) and their educational level is mostly post-secondary or professional degrees. Wouldn't have problems with the usability of the software because of their technical expertise. 

2. **Coaches** – Primarily focused on students sports-related data such as training days, health conditions, etc. They have basic to intermediate technical expertise, and their educational level ranges from secondary education to professional degrees. Wouldn’t have problems navigating the software as long as it is intuitive, fast-loading, and focused on quick access to relevant information.

3. **General Public** – Interested in reading news, blogs, and institutional updates. They have minimal to basic technical expertise, including parents and casual visitors, and their educational level varies from secondary education to university graduates. Wouldn’t face usability issues if the platform remains visually appealing, easy to navigate, and offers instant access to content without complex interactions.

## <a id= "Lim"> 1.4. Limitations </a>
The development of the CEFUSA administrative platform must take into account several limitations that may restrict technical options, functional scope, and implementation strategies. These are detailed below: 

- **Data Privacy Limitation:** The system is restricted by the need to comply with Colombia’s Habeas Data Law (Law 1581 of 2012) and regulations for handling minors’ personal data. As a result, certain information of users under 18 (such as full ID number, address, and contact details) must be masked, hidden, or inaccessible to unauthorized roles, which may limit data availability for some operations and reports.

- **Hardware Limitations:** The application's performance may be impacted by factors such as signal timing, processing capacity, data storage, and network availability, which depend on the technological infrastructure of administrative staff computers and other devices.

- **Concurrent Access Limitation:** The system’s performance may degrade under simultaneous use by multiple roles due to hosting capacity or database concurrency limits, potentially reducing responsiveness unless requests are handled efficiently. 

- **Criticality of the Application:** Though not life-critical, the platform is operationally critical for CEFUSA’s day-to-day management of payments, registrations, and communication. Downtime or data loss could directly affect institutional credibility and user trust. 

- **Safety and Security Considerations:** The CEFUSA football corporation web application must incorporate security protocols to safeguard sensitive user data, maintain data integrity, and effectively prevent unauthorized access.  

# <a id= "Ref"> 2. References </a>

## Technical Dependencies

| **#**      | **Source**| **URL** |**Description**|
|---------|-------------|----------|---------------|
| 1 | **Django Generic Views** | docs.djangoproject.com | Base for the BackEnd operations |
| 2 | **Bootstrap 5 Components** | getbootstrap.com | User Interface styling |
| 3 | **SQLite** | sqlite.org | Data base functionalities | 
| 4 | **HTML** | developer.mozilla.org/en-US/docs/Web/HTML | Structure of the user views |
| 5 | **CSS** | developer.mozilla.org/en-US/docs/Web/CSS | Decoration of the user views |
| 6 | **Django CSRF Protection** | docs.djangoproject.com | Basic security |

## External resources

| **#**      | **Source**| **URL** |**Description**|
|------------|-----------|----------|--------------|
| 1 | **Whatsapp** |whatsapp.com | Logo link to chat with the organization |
| 2 | **OpenAI** | openai.com | Smarter recommendations and automatization.  |
| 3 | **Paola V** | hal.science/hal-02502411 | Template for the specification of requirements in semi-structured natural language |

# <a id= "SR"> 3. Specific requirements </a>

## <a id= "func"> 3.1. Functions </a>

|    **ID**      | **Requirement**| **Priority**|
|---------|-------------|----------|
| **FN-01** | The system shall display a login page to complete the users authentication within 5 seconds under normal conditions. | MUST |
| **FN-02** | The system could display general CEFUSA's Information (tournaments, match day, social media, contact, photos, etc.) for it's users with a maximum charging time of 3 seconds. | COULD |
| **FN-03** | The system could provide administrators with the ability to post CEFUSA's general information (tournaments, match days, etc) in the home page with a maximum uploading time of 4 seconds. | COULD |
| **FN-04** | The system shall provide administrators with the ability to update users information (name, ID, phone number, email, birth date, address, etc.) with a maximum charging time of 3 seconds. | MUST |
| **FN-05** | The system shall provide administrators with the ability to delete Users (a full register) within 3 seconds. | MUST |
| **FN-06** | The system shall provide administrators with the ability to create a new user (name, ID, phone number, email, birth date, address, etc) within 3 seconds. | MUST |
| **FN-07** | The system could provide administrators with the ability to delete the content posted by themselves (news, blogs, tournaments, etc.) in the home page within 5 seconds. | COULD |
| **FN-08** | The system shall display users information (name, ID, phone number, email, birth date, address, etc) depending on advanced criteria (filters) complying with the "habeas data" Colombian-law | MUST |
| **FN-09** | If the administrator requests a data dashboard, then the system should display a detailed and graphical dashboard showing payments and players information filtered according to the administrator’s selected criteria, within 5 seconds. | SHOULD |
| **FN-10** | The system could be able to let users contact support towards WhatsApp hyperlink in a logo that redirects them to the WhatsApp chat with support within 10 seconds. | COULD |
| **FN-11** | The system could display an “About Us” section with information about who we are, mission, vision, and quality policies of CEFUSA within 3 seconds. | COULD |
| **FN-12** | If the administrators request the export data feature then the system could be able to export downloadable information (tables, dataview) IN PDF or CSV format based on the administrator’s selection within 10 seconds. | COULD |
| **FN-13** | After a user is successfully authenticated the system should assign a role-based permission set to the user. If the user is an administrator, they will be able to perfom all CRUD operations, and if is a teacher, they will be able to access user information in read-only mode within 4 second of login. | COULD |
| **FN-14** | The system shall provide administrators with the ability to create a new payment (ID, amount, date, kind of account, account, payment objec) related with a user within 3 seconds. | MUST |
| **FN-15** | The system shall provide administrators with the ability to update payment information (ID, amount, date, kind of account, 16 - account, payment object) with a maximum charging time of 3 seconds. | MUST |
| **FN-16** | The system shall provide admins with the ability to delete payments (a full register) within 3 seconds. | MUST |
| **FN-17** |The system shall display payments information (ID, amount, date, kind of account, account, payment object) depending on advanced criteria (filters) within 3 seconds. | MUST |
| **FN-18** | If a user enters incorrect credentials during the login then the Cefusa system should display an authentication error message within 2 seconds. | SHOULD |
| **FN-19** | If the user presses the “Forgot your password?” link in the login page then the system should be able to send the current password towards the user’s email within 1 minute. | SHOULD |
| **FN-20** | If a user is already logged in then The system could provide users with the ability to log out the web application within 2 seconds. | COULD |


## <a id = "UR" > 3.2. Usability requirements </a>

| **ID**| **Requirement**|
|---------|-------------|
| **UR-01** | If a technical error occurs, then the system shall display a non-technical message that informs the user of the issue and suggests the next step to resolve it (as an example: network error banners include a “Reintentar” button). |
| **UR-02** | While users are navigating the web platform, the interface should provide an intuitive and easy use, following a logical structure that aligns with common design principles and user expectations. |
| **UR-03** | The system shall be visually consistent (layout, typography, icons, spacing, color palette) across all modules (users, payments, dashboards, news) using a single Bootstrap-based style guide. |
| **UR-04** | Pages shall load quickly and feel responsive under normal load. The system shall be able to ensure that all pages load within 3 seconds from any devices with standard internet connections. |
| **UR-05** | The system shall provide immediate, unambiguous feedback for user actions (save, update, payment recorded, content published) via toasts/banners. (Success/failure messages appear within 1 second of completion, stay visible ≥ 3 seconds, and are announced to screen readers). |
| **UR-06** | The system shall prevent common mistakes and provide safe exits for destructive actions (Required fields are marked; delete or irreversible operations require confirmation and offer “Undo” or restore for ≥ 10 seconds where feasible). |
| **UR-07** | The default language shall be Spanish (Colombia), with domain terms aligned to football and administration (as an example: “Jugador”, “Estado de pago”). 100% of end-user strings appear in Spanish; no mixed English placeholders in the shipped UI; date/currency localized (DD/MM/YYYY, COP formatting). |
| **UR-08** | News, tournaments, blogs, and static pages shall use readable typography and layout. |

## <a id= "LDR"> 3.3. Logical database requirements </a>

| **ID**| **Requirement**|
|---------|-------------|
| **LDR-01** |  |
| **LDR-02** |  |
| **LDR-03** |  |
| **LDR-04** |  |
| **LDR-05** |  |


## <a id= "constr"> 3.4. Constraints </a>

The design and implementation of the system will be subject to the following constraints:

| **Category** | **Constraint** |
|--------------|----------------|
| **Branding and Corporate Identity** | - The web application shall adhere to the existing corporate image of CEFUSA, including the official logo, color palette, typography, and visual style guidelines.<br>- Any user interface elements must maintain visual consistency with the established brand identity. |
| **Technology Stack** | - The system shall be developed exclusively using Django (Python) for the backend and Bootstrap for the frontend.<br>- The database engine for the initial version shall be SQLite, with the possibility of migration to another relational database system in future phases.<br>- The application must be deployable on a server environment compatible with Django. |
| **Data Protection and Privacy** | - The system shall comply with data protection regulations applicable in Colombia.<br>- Special care shall be taken when handling personal data of minors, ensuring confidentiality, restricted access, and secure storage.<br>- All data transmissions shall be encrypted using HTTPS. |
| **Software Development Standards** | - The development process shall follow best practices and coding standards for Python and Django, including PEP 8 compliance.<br>- Version control shall be maintained through GitHub, with proper documentation of commits and features.<br>- The system shall comply with the functional and non-functional requirements defined in this SRS. |
| **Operational and Accessibility Constraints** | - The system shall be accessible via modern web browsers (latest two versions of Chrome, Firefox, and Edge).<br>- The interface shall be responsive and usable on desktop and mobile devices.<br>- Accessibility best practices (WCAG 2.1 Level AA) shall be considered to ensure inclusive use, including for users with visual impairments. |
| **Security Constraints** | - The application shall include user authentication and authorization mechanisms.<br>- Passwords shall be stored using secure hashing algorithms.<br>- The system shall prevent unauthorized access through role-based permissions and validation at both client and server levels. |

1. **Branding and Corporate Identity:**
   * The web application shall adhere to the existing corporate image of CEFUSA, including the official logo, color palette, typography, and visual style guidelines.
   * Any user interface elements must maintain visual consistency with the established brand identity.

2. **Technology Stack:**
   * The system shall be developed exclusively using Django (Python) for the backend and Bootstrap for the frontend.
   * The database engine for the initial version shall be SQLite, with the possibility of migration to another relational database system in future phases.
   * The application must be deployable on a server environment compatible with Django.

3. **Data Protection and Privacy:**
   * The system shall comply with data protection regulations applicable in Colombia.
   * Special care shall be taken when handling personal data of minors, ensuring confidentiality, restricted access, and secure storage.
   * All data transmissions shall be encrypted using HTTPS.

4. **Software Development Standards:**
   * The development process shall follow best practices and coding standards for Python and Django, including PEP 8 compliance.
   * Version control shall be maintained through GitHub, with proper documentation of commits and features.
   * The system shall comply with the functional and non-functional requirements defined in this SRS.

5. **Operational and Accessibility Constraints:**
   * The system shall be accessible via modern web browsers (latest two versions of Chrome, Firefox, and Edge).
   * The interface shall be responsive and usable on desktop and mobile devices.
   * Accessibility best practices (WCAG 2.1 Level AA) shall be considered to ensure inclusive use, including for users with visual impairments.

6. **Security Constraints:**
   * The application shall include user authentication and authorization mechanisms.
   * Passwords shall be stored using secure hashing algorithms.
   * The system shall prevent unauthorized access through role-based permissions and validation at both client and server levels.


# <a id= "video"> 4. Video </a>

Add the link to the video, ensuring access: YouTube, Vimeo.
All members must appear in the video.
Video length: minimum 5 minutes - maximum 7 minutes.
Content of the video:
 Name of project or team.
 Problem / opportunity / need.
 Team members.
 Proposed solution (explain your value proposal).
 Top 12 functional requirements (prioritization activity must be done first).

# <a id= "PM"> 5. Project management </a>

[CEFUSA Project Management](https://github.com/AndresVelez31/CEFUSA/wiki)

**[Go back to main page](Home)**