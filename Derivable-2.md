# Table of Contents
* [1. Architecture and data](#Architecture)
     * [1.1. Deployment Diagram](#DD)
     * [1.2. Component diagram](#CD)
     * [1.3 Data Model](#DM)
* [2. Mockups](#Mockups)
* [3. Repository](#Repository)
* [4. Video](#Video)
* [5. Project management](#PM)

# <a id="Architecture"> 1. Architecture and data </a>

## <a id="DD"> 1.1. Deployment Diagram </a>
![A2C38AFA-0223-4FE4-A0B6-43217E22A7B4_1_201_a](https://github.com/user-attachments/assets/f453a658-1b99-4bc2-83bf-3788a121098b)

### **Brief description.**
- Users on PC (Windows, Linux, macOS) or mobile devices (Android, iOS) access the CEFUSA app via HTTP using a browser.
- The Django project runs on a server (Windows, Linux, macOS).
- OS tools: **Python 3.12**, **pip**, **Git**. -> * in the diagram represents: On MacOS is pip3
- Project dependencies from `requirements.txt` : **Django**, **Pillow**, **matplotlib**, **Pandas**.
- Apps: **Payment**, **Dashboard**, **Core**, **User**.
- DB: **SQLite3** with entities Payment, Player, Guardian.
External over HTTP: **Bootstrap Server** (UI).

## <a id="CD"> 1.2. Component diagram </a>

<img alt="Diagrama de Componentes drawio (1)" src="https://github.com/user-attachments/assets/72e217eb-ae62-4e99-813b-d025f4032dc2" />


### Description of the Component Diagram

This is a brief description of each component of the web application that we are developing:

- **user:** First of all, this user application lists CEFUSA players and their guardians with specific details (name, id, etc.). Secondly, user component allows you to search users (players and guardians) by name, identification, city, email, school, etc. Thirdly and finally, this component implements an users CRUD (create, delete, edit).

- **core:** This component implements the Home Page, About Page, and the Administrators Log in and Log out.

- **payment:** This user application lists CEFUSA payments with specific details (date, responsible, amount, id, etc.). Secondly, payment component allows you to search payments by date, id, responsible, etc. Finally, this component implements a payments CRUD (create, delete, edit).

- **dashboard:** This component implements a dashboard to show some general statistics about users and payments by graphics (income, outcome, number of players, etc.).


## <a id="DM"> 1.3 Data Model </a>
<img alt="image" src="https://github.com/user-attachments/assets/05869d00-439f-4daa-bdec-2a2a664e14ff" />

# <a id="Mockups"> 2. Sketches </a>

### Instructions:
* The draft is in a PDF file located in the main project repository.
* It's recommended to open the link in a new tab to avoid leaving the wiki.
* Scroll down a bit, as the content starts a few lines down.

### [PDF con el sketch](https://github.com/AndresVelez31/CEFUSA/blob/main/Sketches.pdf)

# <a id="Repository"> 3. Repository </a>

Here you will be able to see:
- commits from each member.
- requirements.txt file.
- README update with instructions about how tu run the web application.

https://github.com/AndresVelez31/CEFUSA.git

# <a id="Video"> 4. Video </a>
[Derivable 2 Video](https://youtu.be/_Tdbv45cA6k)

# <a id= "PM"> 5. Project management </a>

[CEFUSA Project Management](https://github.com/AndresVelez31/CEFUSA/wiki)

**[Go back to main page](Home)**