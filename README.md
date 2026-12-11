# Hydrosense – Smart Irrigation System 

## Overview
Hydrosense is a smart irrigation and water management project designed to support efficient water usage through scheduling, monitoring and water flow control. It provides separate dashboards for administrators and workers to manage irrigation activities.

## Features
- **User Authentication:** Login and signup functionality with admin and worker roles.
- **Admin Dashboard:** Manage irrigation schedules and review incoming requests.
- **Worker Dashboard:** Submit irrigation schedule requests.
- **Schedule Management:** Add, update, accept and reject irrigation requests.
- **Water Flow Control:** Activate and deactivate water flow through the admin dashboard.
- **Soil Monitoring:** Display soil moisture, temperature and moisture conditions.
- **Weather Information:** Fetch current temperature information using WeatherAPI.
- **Firebase Integration:** Firebase Authentication and Cloud Firestore for user authentication and data management.

## Technologies Used
- HTML5
- CSS3
- JavaScript
- Bootstrap 5
- Firebase Authentication
- Firebase Cloud Firestore
- WeatherAPI

## Project Structure
```text
Hydrosense/
└── Update/
    └── bootstrap/
        ├── Adashboard.html
        ├── Wdashboard.html
        ├── login.html
        ├── signup.html
        ├── css/
        │   ├── login.css
        │   ├── style.css
        │   └── update.css
        ├── js/
        └── images/
```

## Getting Started

1. Download or clone this repository.
2. Open the project folder.
3. Configure your Firebase project and Firestore security rules.
4. Configure the WeatherAPI key securely.
5. Open `login.html` using a local development server or suitable static web server.
6. Sign up or log in using the available user roles.

## Screenshots

### Admin Interface

![Admin Dashboard](Screenshots/Admin_Dashboard.png)

![Admin Home](Screenshots/Admin_Home.png)

![Admin Time Schedule](Screenshots/Admin_Time-Schedule.png)

### Worker Interface

![Worker Dashboard](Screenshots/Worker_Dashboard.png)

![Worker Time Schedule](Screenshots/Worker_Time-Schedule.png)

## Project Objective
The main objective of Hydrosense is to promote efficient water management by combining irrigation scheduling, monitoring and water flow control in one platform.

## Note
This repository contains the project's web application files. Hardware setup and physical sensor connections may require additional components and configuration.

---

**Hydrosense – Smarter Irrigation, Better Water Management.**
