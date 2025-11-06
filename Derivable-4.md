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

Note: the implementation of the requirements for 3rd sprint didn't changed the Data Model. that's why it stills the same as sprint 2

# <a id="branding"> 3. Usability analysis </a>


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
## <a id="WM"> 6.2. Weekly meetings </a>
## <a id="R"> 6.2. Retrospective </a>

[CEFUSA Project Management](https://github.com/AndresVelez31/CEFUSA/wiki)

**[Go back to main page](Home)**