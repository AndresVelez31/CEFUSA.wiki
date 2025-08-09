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

The system to be developed is an **independent web application aimed at the digital transformation of the administrative processes** of the CEFUSA Football Corporation. Currently, the institution manages its information through Excel spreadsheets and informal channels, which generates problems in traceability, human errors, and lack of timely access to data. This program seeks to centralize and digitize the management of data related to **users, payments, sports statistics, institutional news, and informational content**, thereby improving operational efficiency and the experience of all users involved, both administrators and clients. 

The application will allow CEFUSA to manage essential information such as: **registration of players and staff**, including their personal, medical, and sports data; **payment tracking and control**, including payment status, amounts, dates; **generation of administrative dashboards** to support data-driven decision-making; and the **visualization of informational content** such as tournaments, news, blogs, and institutional policies. 

The system will be developed using the **Django framework (Python)**, which offers a robust, secure, and scalable architecture. The frontend design will be implemented using **Bootstrap**, ensuring a modern and responsive user experience across various devices. The initial database will be **SQLite**, due to its ease of integration and lightweight structure, although the system design allows for migration to a more robust solution in later stages if the user base and data volume grow significantly. 

## <a id="ProductFunc"> 1.2. Product functions </a>
The system will support the operational, administrative, and informational processes of the CEFUSA Football Corporation through a centralized web platform. Core functionalities include user registration and profile management (storing personal, medical, and club-related data), role-based access control (administrator, coach, and public user), and payment tracking with details such as amount, status, and history.  

The system will also generate dashboards to visualize key performance indicators and will include tools to export relevant data to support decision-making processes. Additionally, the platform will present dynamic content like news, tournaments, and blog posts, along with static institutional content (mission, vision, quality policies). A direct contact feature via WhatsApp will facilitate communication with the institution. 

## <a id = "UserCha"> 1.3. User characteristics </a>
The intended users of the CEFUSA Football Corporation web application include a diverse group of stakeholders involved in the club’s administrative and sporting activities. The main user groups are: 

1. **Administrative Staff** – Responsible for managing player and staff records, payments, sports statistics, and content publication. They may have varying levels of technical expertise, from basic to intermediate, and are accustomed to working with Excel spreadsheets and informal communication channels. 

2. **Coaches** – Primarily focused on sports-related data such as training attendance, match performance, and tournament updates. They may use the platform sporadically and require an intuitive interface with quick access to relevant information, often from mobile devices. 

3.  **General Public** – Interested in reading news, blogs, and institutional updates. They will interact with the public-facing sections of the platform, often on mobile, with no need for authentication. 


**General Characteristics Influencing Usability:**

* **Educational Level**: Ranges from secondary education to professional degrees, with no assumption of advanced technical training. 

* **Technical Expertise:** Varies from minimal (parents or casual visitors) to intermediate (administrators familiar with office software). The interface must be intuitive and self-explanatory. 

* **Device Usage:** Mixed use of desktops in offices or laptops at home, therefore, the platform must be fully responsive. 

* **Language:** Primary language is Spanish (Colombia), with football-specific terminology for ease of understanding. 

* **Time Availability:** Many users, particularly coaches and administrators, have limited time to perform digital tasks, so workflows should be optimized for speed and minimal clicks. 

The application’s usability must accommodate this variety of users by offering a clean, consistent, and responsive design that supports both quick interactions and more complex administrative tasks without requiring extensive training. 

## <a id= "Lim"> 1.4. Limitations </a>
The development of the CEFUSA administrative platform must take into account several limitations that may restrict technical options, functional scope, and implementation strategies. These are detailed below: 

**Regulatory Policies:** The platform must comply with Colombian regulations related to data protection, especially regarding the management of personal, medical, and financial data of minors (players). This restricts how data is stored, processed, and shared, requiring strict user authentication, limited access by roles, and encrypted data handling. 

**Hardware Limitations:** The application's performance may be affected by some limitations including signal timing requirements and processing capacity, may affect the application's performance, potentially reducing its responsiveness and overall functionality. Therefore, Depending on the technological infrastructure available (Administrative staff computers and electronic resources and devices), there may be limitations in terms of processing capacity, data storage and availability of communication networks. 

**Interfaces to Other Applications:** While no third-party integrations are planned initially, future compatibility with accounting or payment systems ( PayU, PSE, Wompi) may be required. This imposes a limitation on how APIs are structured and requires the architecture to support potential extensions. 

**Parallel Operation:** The application must support simultaneous access by administrators, coaches, and general people. Limitations may arise from the hosting environment or database concurrency, requiring efficient request handling and avoidance of blocking operations to maintain system responsiveness. 

**Audit Functions:** The system must log key events such as login attempts, payment modifications, and data updates for accountability. However, excessive audit granularity may affect performance and storage. A balance must be found between traceability and performance. 

**Control Functions:** Role-based access control will be implemented, but complexity in defining fine-grained permissions (such as the partial visibility by coaches) could limit flexibility. Controls must be simple, maintainable, and based on clearly defined roles (Admin, Coach, Public). 

**Signal Handshake Protocols:** As a web-based system operating over HTTP/HTTPS, classic handshake protocols like XON-XOFF or ACK-NACK are not directly applicable. However, network latency, timeout management, and acknowledgment of success/failure in requests (via HTTP status codes and messages) must be handled carefully to ensure reliable communication. Therefore, factors like network congestion, synchronization errors, or issues in data reception could impact the reliability and efficiency of communication between components. 

**Quality Requirements:** Ensuring adherence to quality requirements (encompassing reliability, scalability, and performance) may introduce significant constraints on the design and development of the CEFUSA football corporation web application. These constraints necessitate meticulous planning and strategic decision-making to guarantee that the final product aligns with client expectations. 

**Criticality of the Application:** Though not life-critical, the platform is operationally critical for CEFUSA’s day-to-day management of payments, registrations, and communication. Downtime or data loss could directly affect institutional credibility and user trust. 

**Safety and Security Considerations:** The CEFUSA football corporation web application must incorporate robust security protocols to safeguard sensitive user data, maintain data integrity, and effectively prevent unauthorized access. 

**Physical/Mental Considerations:** Some users, especially parents or older staff members, may have reduced digital literacy or mild visual impairments, so is necessary to ensure the application is inclusive and accessible to users with disabilities or special needs, potentially imposing constraints on design and usability. Therefore, the platform must avoid information overload, maintain visual clarity, and ensure accessibility through contrast, font size, and logical navigation.  

# <a id= "Ref"> 2. References </a>

**a) Sample Input/Output Formats, Cost Analysis, and User Feedback**

* **Sample Input:** Player registration form including fields such as full name, date of birth, medical information, payment status, and team assignment. 

* **Sample Output:** Administrative dashboard showing key metrics (active players, pending payments, upcoming tournaments) 

* **User Feedback:** Informal interviews with administrative staff and coaches revealed the need for quick, mobile-friendly access to sports statistics and payment information. 

* **Cost Analysis:** Initial implementation on Django + Bootstrapwith SQLite will minimize infrastructure costs, with the possibility to migrate to MySQL when scaling. 

**b) Supporting/Background Information**

* Current operations rely heavily on Excel spreadsheets (database) and informal communication channels (WhatsApp, verbal updates), creating traceability and error issues. 

* Users could have different role been the most basic (parents/public) to intermediate (administrative staff familiar with office tools). 

* The platform must remain bilingual-ready, though the initial release will be Spanish-only. 

**c) Description of the Problem to Be Solved**

The lack of a centralized, secure, and accessible platform for managing administrative and sports-related information results in: 

* Data fragmentation across multiple spreadsheets and communication tools. 

* Inefficient processes for payment tracking, record updates, and content publication. 

* Limited visibility of sports statistics and institutional information for coaches, players, and the public (parents or interested people). 


The system will centralize all information in a single, responsive, and role-controlled web application, improving data integrity, decision-making, and user satisfaction. 

 
**d) Special Packaging Instructions**

* **Deployment:** Delivered a Django application with Bootstrap-based frontend and SQLite database (with migration capability). 

* **Security:** Data encrypted in transit (HTTPS) and at rest (database encryption for sensitive fields). 

* **Initial Loading:** Database populated with existing player and staff records from current Excel files; migration scripts provided. 

* **Hosting Requirements:** Compatible with Linux-based VPS or cloud services with Python 3.10+. 

# <a id= "SR"> 3. Specific requirements </a>

## <a id= "func"> 3.1. Functions </a>

| **ID**      | **Requirement**| **Priority**|
|---------|-------------|----------|
| **FN-01** | The system shall display a login page to complete the user's authentication within 5 seconds under normal conditions. | MUST |
| **FN-02** | The system could display general CEFUSA's information for its users with a maximum loading time of 3 seconds. | COULD |
| **FN-03** | The system could provide administrators with the ability to post CEFUSA’s general information (tournaments, match days, etc.) with a maximum uploading time of 4 seconds. | COULD |
| **FN-04** | The system shall provide administrators with the ability to update users' information (name, ID, phone number, email, birth date, address, etc.) with a maximum loading time of 3 seconds. | MUST |
| **FN-05** | The system shall provide administrators with the ability to delete users (a full register) within 3 seconds. | MUST |
| **FN-06** | The system shall provide administrators with the ability to create a new user (name, ID, phone number, email, birth date, address, etc.) within 3 seconds. | MUST |
| **FN-07** | The system could provide administrators with the ability to delete the content posted by themselves (news, blogs, tournaments, etc.) within 5 seconds. | COULD |
| **FN-08** | While a privileged role (teachers, administrators, and accounting staff) is on the user's information page, the system shall display users' information (name, ID, phone number, email, birth date, address, etc.) depending on advanced criteria (filters) within 3 seconds. | MUST |
| **FN-09** | If the administrator requests a data dashboard, the system should display a detailed and graphical dashboard showing payments, attendance, and player performance statistics, filtered according to the administrator’s selected criteria, within 5 seconds. | SHOULD |
| **FN-10** | The system could let users contact support through a WhatsApp hyperlink in a logo that redirects them to the WhatsApp chat with support within 10 seconds. | COULD |
| **FN-11** | The system could display an “About Us” section with information about who we are, mission, vision, and quality policies of CEFUSA within 3 seconds. | COULD |
| **FN-12** | If the administrators request the export data feature, then the system could export downloadable information (tables, data view) in PDF or CSV format based on the administrator’s selection within 10 seconds. | COULD |
| **FN-13** | The CEFUSA system could assign predefined roles to a user upon login, enforcing CRUD-level permissions based on role definitions within 3 seconds under normal conditions. | COULD |
| **FN-14** | The system shall provide administrators with the ability to create a new payment (ID, amount, date, kind of account, account, payment object) related to a user within 3 seconds. | MUST |
| **FN-15** | The system shall provide administrators with the ability to update payment information (ID, amount, date, kind of account, account, payment object) with a maximum loading time of 3 seconds. | MUST |
| **FN-16** | The system shall provide admins with the ability to delete payments (a full register) within 3 seconds. | MUST |
| **FN-17** | While a privileged role (teachers, administrators, and accounting staff) is on the payments information page, the system shall display payments information (ID, amount, date, kind of account, account, payment object) depending on advanced criteria (filters) within 3 seconds. | MUST |
| **FN-18** | If a privileged user (teachers, administrators, and accounting staff) enters incorrect credentials during the login, then the CEFUSA system should display an authentication error message within 2 seconds. | SHOULD |
| **FN-19** | If the user presses the “Forgot your password?” link on the login page, then the system should be able to send the current password to the user’s email within 1 minute. | SHOULD |
| **FN-20** | The system could provide privileged roles (teachers, administrators, and accounting staff) with the ability to log out of the web application within 4 seconds. | COULD |


## <a id = "UR" > 3.2. Usability requirements </a>

| **ID**| **Requirement**|
|---------|-------------|
| **UR-01** | If a technical error occurs, then the system shall display a clear and non-technical message that informs the user of the issue and suggests the next step to resolve it (as an example: network error banners include a “Reintentar” button). |
| **UR-02** | While users are navigating the web platform, the interface should provide an intuitive and easy use, following a logical structure that aligns with common design principles and user expectations. |
| **UR-03** | The system shall be visually consistent (layout, typography, icons, spacing, color palette) across all modules (users, payments, dashboards, news) using a single Bootstrap-based style guide. |
| **UR-04** | Pages shall load quickly and feel responsive under normal load. The system shall be able to ensure that all pages load within 3 seconds from any devices with standard internet connections. |
| **UR-05** | The system shall provide immediate, unambiguous feedback for user actions (save, update, payment recorded, content published) via toasts/banners. (Success/failure messages appear within 1 second of completion, stay visible ≥ 3 seconds, and are announced to screen readers). |
| **UR-06** | The system shall prevent common mistakes and provide safe exits for destructive actions (Required fields are marked; date pickers restrict invalid dates; delete or irreversible operations require confirmation and offer “Undo” or restore for ≥ 10 seconds where feasible). |
| **UR-07** | The default language shall be Spanish (Colombia), with domain terms aligned to football and administration (as an example: “Jugador”, “Estado de pago”). 100% of end-user strings appear in Spanish; no mixed English placeholders in the shipped UI; date/currency localized (DD/MM/YYYY, COP formatting). |
| **UR-08** | The UI shall adapt to the user’s role (administrator, coach, public) by showing only allowed actions and greying out/omitting restricted controls (Attempting a restricted URL shows a friendly “No autorizado” page with a path back). |
| **UR-09** | News, tournaments, blogs, and static pages shall use readable typography and layout. |
| **UR-10** | Session timeouts shall warn users before logout and preserve unsaved work when possible (Warning banner appears ≥ 60 seconds before timeout; clicking “Extend session” prevents logout). |


## <a id= "LDR"> 3.3. Logical database requirements </a>

| **ID**| **Requirement**|
|---------|-------------|
| **LR-01** | The system shall be able to store detailed information from each user (players) such as full name, medical notes, contact information, and training category. Each user record shall have a unique ID to ensure data integrity. |
| **LR-02** | During system operation, access to restricted information shall be controlled based on the user's role, where administrators must be able to view all user information including payment records. Coaches should only access player information from their assigned training groups, and guardians should be able to view information from their own children and billing information. |
| **LR-03** | All user passwords stored in the database shall be encrypted to safeguard important user data, avoiding unauthorized access. |
| **LR-04** | The system shall provide defined relationships between entities to ensure secure and organized data access. For example, players must be linked to guardians and training groups. These relationships will be handled using primary and foreign keys. |
| **LR-05** | The system shall be able to support simultaneous access from different user roles (administrators, coaches, guardians, and players) ensuring data consistency and preventing data corruption. |


## <a id= "constr"> 3.4. Constraints </a>

The design and implementation of the system will be subject to the following constraints:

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