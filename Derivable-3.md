# Table of Contents
* [1. Architecture and data updated](#Architecture)
     * [1.1. Deployment Diagram](#DD)
     * [1.2. Component diagram](#CD)
     * [1.3 Data Model](#DM)
* [2. Corporate image](#branding)
* [3. Repository](#Repository)
* [4. Video](#Video)
* [5. Project management](#PM) 

# <a id="Architecture"> 1. Architecture and data </a>

## <a id="DD"> 1.1. Deployment Diagram </a>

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

## <a id="CD"> 1.2. Component diagram </a>


### Description of the Component Diagram (Updated)

<img alt="Diagrama de Componentes" src="https://github.com/user-attachments/assets/5344e8c5-d675-4dcf-a869-0905583d9259" />


This is a brief description of each component of the web application that we are developing:

- **user:** First of all, this user application lists CEFUSA players and their guardians with specific details (name, id, etc.). Secondly, user component allows you to search users (players and guardians) by name, identification, city, email, school, etc. Thirdly and finally, this component implements an users CRUD (create, delete, edit).

- **core:** This component implements the Home Page, About Page, and the Administrators Log in and Log out.

- **payment:** This user application lists CEFUSA payments with specific details (date, responsible, amount, id, etc.). Secondly, payment component allows you to search payments by date, id, responsible, etc. Finally, this component implements a payments CRUD (create, delete, edit).

- **dashboard:** This component implements a dashboard to show some general statistics about users and payments by graphics (income, outcome, number of players, etc.).

## <a id="DM"> 1.3 Data Model </a>
<img alt="image" src="https://github.com/user-attachments/assets/05869d00-439f-4daa-bdec-2a2a664e14ff" />

Note: the implementation of the requirements for 3rd sprint didn't changed the Data Model. that's why it stills the same as sprint 2

# <a id="branding"> 2. Corporate Image </a>

<img  alt="Screenshot 2025-10-14 at 12 04 14 PM" src="https://github.com/user-attachments/assets/138ffcc4-e821-459d-a6ae-fac6e96044df" />
<img  alt="Screenshot 2025-10-14 at 12 04 27 PM" src="https://github.com/user-attachments/assets/726407c0-e899-4646-8889-ea28c084e704" />
<img alt="Screenshot 2025-10-14 at 12 04 37 PM" src="https://github.com/user-attachments/assets/ea4bb341-a25f-4f35-9e62-5563a7eaf5f5" />
<img  alt="Screenshot 2025-10-14 at 12 04 46 PM" src="https://github.com/user-attachments/assets/fc8a221e-3aba-4f23-8de4-895c7c9b34f5" />
<img  alt="Screenshot 2025-10-14 at 12 04 56 PM" src="https://github.com/user-attachments/assets/6c808ed3-65fa-415c-9a6b-d43b3b8dc02e" />
<img  alt="Screenshot 2025-10-14 at 12 05 18 PM" src="https://github.com/user-attachments/assets/bd370b68-b525-4f30-b8b9-f9e83a96a202" />

# Screenshots of interfaces with integrated brand identity

<img  alt="captura web cefusa 1" src="https://github.com/user-attachments/assets/b3565dd7-ed3a-49fa-9b86-e182d9fc3cd6" />
<img  alt="captura web cefusa 2" src="https://github.com/user-attachments/assets/fc37ff67-7cf8-4d25-ac2a-4c51ec60f5d4" />
<img  alt="captura web cefusa 3" src="https://github.com/user-attachments/assets/dd22a16a-914a-4cab-8d1a-c120f579f566" />
<img  alt="captura web cefusa 4" src="https://github.com/user-attachments/assets/285ad90b-63bf-4e2c-863e-34b59e194b03" />





# <a id="Repository"> 3. Repository </a>

Here you will be able to see:
- commits from each member.
- requirements.txt file.
- README update with instructions about how tu run the web application.

https://github.com/AndresVelez31/CEFUSA.git

# <a id="Video"> 4. Video </a>
[Derivable 3 Video](https://youtu.be/pnz8hUAPrvE?si=lcFXOxmjNVNIEVYv)

# <a id= "PM"> 5. Project management </a>

[CEFUSA Project Management](https://github.com/AndresVelez31/CEFUSA/wiki)

**[Go back to main page](Home)**