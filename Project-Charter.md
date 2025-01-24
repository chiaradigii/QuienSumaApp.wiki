# Project Name

### Quien Suma

# Executive Summary
"Quien Suma" is an innovative web application designed to solve common challenges in amateur and recreational soccer. Its primary goal is to connect soccer teams that need additional players with individuals passionate about the sport, enabling them to join a team or enjoy occasional matches.

# Identified Challenges

* Difficulty finding players: Many amateur soccer teams struggle to fill rosters, often leading to match cancellations.
* Inefficient coordination: Matches and events are poorly organized, resulting in unsatisfactory experiences.
* Fragmented participation: The lack of centralized platforms limits seamless involvement.
* Economic barriers: High costs associated with tournaments and soccer schools restrict accessibility.

# Solution

"Quien Suma" tackles these challenges by providing:
* User Registration: Create detailed profiles with preferences like positions and age.
* Match Organization: Tools for scheduling and managing games.
* Match Discovery: Lists of upcoming matches with filters for preferences.
* Communication Tools: Messaging systems for seamless coordination.
* Google Maps Integration: Real-time match location visualization.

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

## Technology Stack

* Backend Framework: Django (Python)
* Database: PostgreSQL
* Frontend Technologies: HTML, CSS, JavaScript, Bootstrap
* Real-Time Features: Redis, WebSockets
* APIs: Google Maps API