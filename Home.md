# Project Name

### Quien Suma

# Executive Summary
### Connecting Amateur Football Enthusiasts
"Quien Suma" is an innovative web application designed to address and solve common challenges in amateur and recreational football. Its main objective is to connect teams in need of additional players with individuals passionate about football, enabling them to join teams or enjoy occasional matches.

# Identified Challenges

* Difficulty finding players, leading to match cancellations.
* Inefficient coordination of matches and events.
* High costs of football schools and tournaments excluding many.

# The Solution
offers a practical solution to these challenges through a web application that facilitates connections between teams and players. Key functionalities include:

* User Registration: Quick and easy processes to create profiles, specifying preferences like positions and age.
* Match Organization and Management: Tools to plan and coordinate matches.
* Upcoming Match Visualization: Displays matches with their locations, available spots, player registrations, and game types.
* User Communication: A messaging system to coordinate match details among players.
* Available Match Search: Advanced filters to find matches by preference.
* Google Maps Integration: Real-time visualizations of match locations to help users find nearby games.

# Project Scope:
* Complete web application development.
* Database setup and management.
* Google Maps integration.
* Creation of user and technical documentation.

# Project Objectives
The primary objective of QuienSuma is to develop a web platform that facilitates connections between amateur football teams and individual players, improving organization and participation in recreational football.

## Specific Objectives:
1. User Registration and Management:
* Implement a simple and efficient registration process for players to create detailed profiles with personal and sports information.
* Provide tools for users to manage and update their profiles, including password reset options.

2. Match Organization and Management:
* Develop functionalities for planning and coordinating matches, allowing teams to organize events and manage their player lists.
* Enable visualization of upcoming matches with details like location, time, and team requirements.

3. User Communication:
* Implement an internal messaging system for players and teams to coordinate match details and address queries.
* Develop real-time notifications to keep users informed about updates and changes to matches.

4. Match Search and Filtering:
* Provide advanced filters for players to find matches based on preferences like location, football type, and availability.
* Integrate Google Maps to display exact match locations and simplify logistics.
5. Team and Player Management:
* Allow teams to search and recruit additional players when necessary, ensuring rosters are complete and matches aren’t canceled.
* Provide tools for teams to manage their player lists, including viewing and updating rosters.

6. Security and Privacy:
* Ensure the platform complies with data protection regulations, guaranteeing user information privacy and security.
* Implement security measures to protect user accounts against unauthorized access.

7. Intuitive User Interface:
* Develop an intuitive and user-friendly interface, enabling players and teams to navigate the platform easily.
* Provide technical documentation and user guides to facilitate application use.

8. Scalability and Expansion:
* Design the platform to be scalable, supporting a growing number of users and matches without compromising performance.
* Plan for future expansion to other regions and sports, adapting the platform to new needs and opportunities.


***


# Technical Framework:
* Development: Django (Python), PostgreSQL, Bootstrap for responsive design.
* Frontend Frameworks: Interactive user interfaces integrated with Django Rest Framework.
* Hosting and APIs: Cloud hosting with Google Maps integration.


# Installation Guide

## Prerequisites

* Python 3.11
* PostgreSQL
* Redis: For real-time messaging and notifications.
* Installation Steps

## Clone the Repository:

`git clone https://github.com/chiaradigii/QuienSumaApp.git`
`cd QuienSumaApp`

## Set Up a Virtual Environment (optional):

`python -m venv env`
`source env/bin/activate ` # For Linux/Mac
`env\Scripts\activate `    # For Windows

## Install Dependencies:
pip install -r requirements.txt
Configure the Database: Update the DATABASES setting in settings.py with your PostgreSQL credentials:
`DATABASES = {`
    `'default': {`
        `'ENGINE': 'django.db.backends.postgresql',`
        `'NAME': 'your_database_name',`
        `'USER': 'your_username',`
        `'PASSWORD': 'your_password',`
        `'HOST': 'localhost',`
        `'PORT': '5432',`
    `}`
`}`

## Then migrate:
`python manage.py migrate`

## Run Redis:
`redis-server`

## Start the Application:
`daphne -p 8000 web_project.asgi:application`

Access the App: Open http://127.0.0.1:8000/ in your browser.

# Features

## Key Functionalities

* User Registration and Profile Management:
* Simple user registration with detailed profile setup.
* Secure password management.
* Match Organization:
* Schedule matches with specific details (type of soccer, number of players, location).
* Manage participants.
* Match Discovery:
* Search for matches based on preferences like location, time, and type of game.
* View match details including availability.
* Real-Time Communication:
* In-app messaging for coordination.
* Notifications for updates.
* Google Maps Integration:
* Display match locations with real-time updates.
* Development and Architecture

# Project Deliverables:
The system will be complemented by supporting documents, including:

* Project charter.
* Scope statement document.
* Quality plan.
* System documentation and user manual.
* The software system itself.

# Project Scope Understanding:
The QuienSuma project aims to develop a software platform addressing existing challenges in amateur football. The scope is defined as follows:

### Technical Scope:
* Use of Django (Python) for web development.
* PostgreSQL for database management.
* HTML, CSS, JavaScript, and Bootstrap for UI design.
* Google Maps API for match locations.
* Redis for session management and task queues.

### Functional Scope:
* User registration and detailed profile creation.
* Match organization with scheduling, location, and player requirements.
* Advanced search filters and real-time communication.
* Management tools for teams and individual participants.
