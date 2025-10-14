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


### **Brief description (Updated).**
- Users on PC (Windows, Linux, macOS) or mobile devices (Android, iOS) access the CEFUSA app via HTTP using a browser.
- The Django project runs on a server (Windows, Linux, macOS).
- OS tools: **Python 3.12**, **pip**, **Git**. -> * in the diagram represents: On MacOS is pip3
- Project dependencies from `requirements.txt` : **Django**, **Plotly**, **Pandas**.
- Apps: **Payment**, **Dashboard**, **Core**, **User**.
- DB: **SQLite3** with entities Payment, Player, Guardian.
External over HTTP: **Bootstrap Server** (UI).

## <a id="CD"> 1.2. Component diagram </a>


### Description of the Component Diagram (Updated)

This is a brief description of each component of the web application that we are developing:

- **user:** First of all, this user application lists CEFUSA players and their guardians with specific details (name, id, etc.). Secondly, user component allows you to search users (players and guardians) by name, identification, city, email, school, etc. Thirdly and finally, this component implements an users CRUD (create, delete, edit).

- **core:** This component implements the Home Page, About Page, and the Administrators Log in and Log out.

- **payment:** This user application lists CEFUSA payments with specific details (date, responsible, amount, id, etc.). Secondly, payment component allows you to search payments by date, id, responsible, etc. Finally, this component implements a payments CRUD (create, delete, edit).

- **dashboard:** This component implements a dashboard to show some general statistics about users and payments by graphics (income, outcome, number of players, etc.).

## <a id="DM"> 1.3 Data Model </a>
<img alt="image" src="https://github.com/user-attachments/assets/05869d00-439f-4daa-bdec-2a2a664e14ff" />

Note: the implementation of the requirements for 3rd sprint didn't changed the Data Model. that's why it stills the same as sprint 2

# <a id="branding"> 2. Corporate Image </a>

MANUAL DE MARCA.pdf


# <a id="Repository"> 3. Repository </a>

Here you will be able to see:
- commits from each member.
- requirements.txt file.
- README update with instructions about how tu run the web application.

https://github.com/AndresVelez31/CEFUSA.git

# <a id="Video"> 4. Video </a>
[Derivable 3 Video](Link)

# <a id= "PM"> 5. Project management </a>

[CEFUSA Project Management](https://github.com/AndresVelez31/CEFUSA/wiki)

**[Go back to main page](Home)**