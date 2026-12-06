<div align="center">🏆 Sports Eligibility Management System

A Web-Based Sports Participant Management Application

"🌐 Live Demo" (https://sports-eligibility-system.onrender.com/)

Developed using Python, Flask, SQLite, HTML and CSS

</div>---

📌 Project Overview

The Sports Eligibility Management System is a web-based application developed using Python and Flask to manage sports participants and automatically check their eligibility based on age, sport and competition level.

✨ Key Features

1. Dashboard

Displays three summary cards:

- Total Participants
- Eligible Participants
- Not Eligible Participants

2. Participant Registration

Allows administrators to register participants using five fields:

- Participant Name
- Age
- Gender (Male, Female, Other)
- Sports Name
- Competition Level

3. View Participants

Displays participant information in a table with the following columns:

Participant Name | Age | Gender | Sports Name | Competition Level | Eligibility Status | Actions

4. Manage Participants

- Edit existing participant details.
- Delete participant records.

5. Automated Eligibility Checking

Automatically evaluates participant eligibility when adding or updating participant details.

6. Secure Authentication

- Admin Login and Logout
- Password Hashing
- JWT-Based Authentication

🎨 Design & Color Palette

The application uses a simple and clean design with the following colors:

Color| Hex Code| Usage
Green| "#006B54"| Sidebar, buttons, table headers and eligible badges
Golden Yellow| "#C8A91F"| Borders, highlights and edit buttons
Off-White| "#F0F0E8"| Application background
White| "#FFFFFF"| Cards, tables and input fields

⚖️ Eligibility Rules

Eligibility is evaluated using conditional statements in Python.

Primary Level

- Permitted Age: 6 to 12 years
- Boxing and Wrestling are not permitted at this level.

High School Level

- Permitted Age: 13 to 18 years

Major-Competitive Level

- Permitted Age: 18 to 35 years

Participants outside the specified age limits or with restricted sport combinations are marked as Not Eligible.

🛠️ Technologies Used

Technology| Purpose
Python| Backend Programming
Flask| Web Framework
HTML| Page Structure
CSS| Page Styling
SQLite| Database Management
Flask-JWT-Extended| Authentication
GitHub| Source Code Management
Render| Application Deployment

🗄️ Database Structure

Database Name: "sports_system.db"

Table Name: "participants"

Column| Data Type| Description
id| INTEGER PRIMARY KEY AUTOINCREMENT| Unique record ID
name| TEXT| Participant Full Name
age| INTEGER| Age of Participant
gender| TEXT| Gender
sport| TEXT| Selected Sports Name
level| TEXT| Selected Competition Level
eligibility| TEXT| Automatically assigned eligibility status

The database also contains an "admins" table for administrator login information.

🚀 How to Run the Project

Step 1: Open the project folder

Open the project directory in VS Code.

Step 2: Open the terminal

Open a terminal inside the project folder.

Step 3: Install dependencies

pip install -r requirements.txt

Step 4: Run the Flask application

python app.py

Step 5: Open the application

Visit the following address in your browser:

http://127.0.0.1:5000/

📁 Project Directory Structure

Sports-Eligibility-Management-System/
│
├── app.py
├── requirements.txt
├── sports_system.db
├── README.md
│
├── static/
│   └── css/
│       └── style.css
│
└── templates/
    ├── base.html
    ├── login.html
    ├── dashboard.html
    ├── participants.html
    ├── add_participant.html
    └── edit_participant.html

🎯 Project Objective

Developed as a BCA mini-project to gain practical experience in Python programming, Flask web development, SQLite database management and building web-based applications.

---

<div align="center">⭐ Thank You for Visiting My Project!

Sports • Technology • Management

</div>

# Sports Eligibility Management System


---

## 🌐 Live Demo
**Access the live application here:**

https://sports-eligibility-system.onrender.com/

The application is deployed on Render. You can viist the live website to explore its functionality

---

## 📌 Project Overview

The **Sports Eligibility Management System** is a web-based application developed using Python and Flask to manage sports participants and automatically check their eligibility.

### Key Features
- **Dashboard:** Displays three clean summary cards:
  - Total Participants
  - Eligible Participants
  - Not Eligible Participants
- **Participant Registration:** Registration using 5 fields:
  - Participant Name
  - Age
  - Gender (`Male`, `Female`, `Other`)
  - Sports Name
  - Competition Level
- **View Participants:** Tabular display showing ONLY the required columns:
  `Participant Name | Age | Gender | Sports Name | Competition Level | Eligibility Status | Actions`
- **Actions:** Edit and Delete participant records
- **Automated Eligibility Checking:** Instant evaluation upon adding or updating participant details.

---


## 🎨 Design & Color Palette

- **Green:** `#006B54` (Primary brand color for sidebar header, table headers, buttons, eligible badges)
- **Golden Yellow:** `#C8A91F` (Accent color for borders, highlights, edit buttons)
- **Off-white:** `#F0F0E8` (Application background)
- **White:** `#FFFFFF` (Card containers, tables, and input elements)

---

## ⚖️ Eligibility Rules

Eligibility is evaluated using beginner-friendly conditional logic:

1. **Primary Level:**
   - Permitted Age: **6 to 12 years**
   - Restriction: Combat sports (*Boxing* and *Wrestling*) are **Not Eligible** at Primary Level for student safety.
2. **High School Level:**
   - Permitted Age: **13 to 18 years**
3. **Major-Competitive Level:**
   - Permitted Age: **18 to 35 years**

Participants outside these age brackets or restricted sport combinations are marked as **Not Eligible**.

---
## 🛠️ **Technologies used**

- Python
- Flask
- HTML
- CSS
- SQLite

---

## 🗄️ Database Structure (`sports_system.db`)

SQLite database table `participants`:
| Column | Type | Description |
|---|---|---|
| `id` | INTEGER PRIMARY KEY AUTOINCREMENT | Unique record ID (internal only) |
| `name` | TEXT | Participant Full Name |
| `age` | INTEGER | Age of Participant |
| `gender` | TEXT | Gender (Male, Female, Other) |
| `sport` | TEXT | Selected Sport Name |
| `level` | TEXT | Selected Competition Level |
| `eligibility`| TEXT | Automatically assigned status (`Eligible` / `Not Eligible`) |

---

## 🚀 How to Run the Project

### Option 1: One-Click Run (Windows)
Double-click `run.bat` in the project root folder.

### Option 2: Command Line
1. Open terminal in the project directory:
   ```bash
   cd "c:\mini project"
   ```
2. Install dependencies (if not already installed):
   ```bash
   pip install -r requirements.txt
   ```
3. Run the Flask application:
   ```bash
   python app.py
   ```
4. Open your browser and go to:
   ```
   http://127.0.0.1:5000/
   ```

---

## 📁 Project Directory Structure

```
c:\mini project\
│
├── app.py                     # Main Flask application & routes & logic
├── database.db / sports_system.db  # SQLite database (auto-created)
├── requirements.txt           # Python dependencies
├── run.bat                    # 1-click Windows runner
├── README.md                  # Project documentation
│
├── static/
│   └── css/
│       └── style.css          # Clean custom CSS styles
│
└── templates/
    ├── base.html              # Main layout with sidebar
    ├── dashboard.html         # Dashboard with 3 cards
    ├── participants.html      # Participants table (7 columns)
    ├── add_participant.html   # 5-field registration form
    └── edit_participant.html  # 5-field edit form
```
---

## **Project Objective**
Developed as a BCA mini-project to gain practical experience in Python,Flask,SQLite and web development.
