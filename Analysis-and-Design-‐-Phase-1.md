_Quien SumaA_
_uthor: Chiara Di Giannantonio_

***

# Functional and Non-Functional Requirements

## Functional Requirements

1. User Registration (RF-001):
* Allow users to create accounts with details like name, email, and password.
* Acceptance Criteria: Users must fill mandatory fields, receive confirmation upon registration, and log in with their credentials.

2. Login (RF-002):

* Enable secure login with username and password.
* Acceptance Criteria: Only valid credentials should allow access.

3. User Profile (RF-003):

* Provide detailed profiles for users with personal and game preferences.
* Acceptance Criteria: Users can complete and update their profiles.

4. Match Organization (RF-004):

* Registered users can create matches specifying date, time, location, and player requirements.
* Acceptance Criteria: All required fields must be completed.

5. Match Viewing (RF-005):

* Display a list of available matches with detailed information.
* Acceptance Criteria: Users can filter and search matches easily.

6. Match Joining Requests (RF-006):

* Users can request to join matches and communicate with organizers via chat.
* Acceptance Criteria: Organizers can accept/reject requests and notify users.

7. User Search (RF-007):

* Allow searching for users by name and view their profiles.
* Acceptance Criteria: Search results should be accurate, displaying game preferences and statistics.

8. Notification Management (RF-008):

* Provide real-time notifications for events like match updates and messages.
* Acceptance Criteria: Notifications should be displayed and accessible in real-time.

## Non-Functional Requirements

1. Security (NFR-001):

* Use secure encryption protocols to protect user data.
* Acceptance Criteria: Sensitive data, like credentials, must be securely stored and transmitted.

2. Performance (NFR-002):

* Ensure efficient load times and system performance.
* Acceptance Criteria: Page load times should not exceed 5 seconds.

3. Intuitive UI (NFR-003):

* Provide a user-friendly interface for seamless interactions.
* Acceptance Criteria: Users can complete core tasks in fewer than 3 clicks.

4. Multi-Device Compatibility (NFR-004):

* Ensure functionality across devices (mobile, tablet, desktop).
* Acceptance Criteria: Interface must adapt to various screen sizes and be compatible with major browsers.

# Scope Definition

## Scope Inclusions

* User Registration and Authentication: Personalized accounts and secure login.
* Match Organization: Match creation with detailed information.
* Joining Matches: Request to join matches, communicate with organizers.
* User Profiles: Searchable, detailed profiles with integrated communication.
* Notifications: Real-time updates on match and system activity.
* Intuitive Interface: Streamlined user experiences across devices.
* Security and Privacy: Data protection and transaction security.

## Scope Exclusions

Financial transactions, court reservations, tournament management, sports equipment sales, and social media integrations.

# Class Diagram Overview

<img width="942" alt="image" src="https://github.com/user-attachments/assets/58646bb5-1bf0-430f-aa7d-ac188404be9e" />


Player Class: Represents application users with personal details and game preferences.
* Attributes: User ID, name, email, gender, date of birth, location, preferred position, profile photo.
* Methods: Calculate age.

Match Class: Represents football events with logistical details.

* Attributes: Match type, available slots, date/time, location, gender.
* Methods: Update slots, join, leave.

Location Class: Manages geographic details.
* Attributes: Address, geolocation.
* Methods: Save and update location.

Position Slots Class: Manages player positions and slots.
* Attributes: Position type, total slots, occupied slots.
* Methods: Save changes.

Chat Session Class: Handles communication between players.
* Methods: Start or retrieve chat sessions.

Join Request Class: Manages player requests to join matches.
* Attributes: Status (pending, accepted, rejected), request date.
* Methods: Accept, reject.

Message Class: Represents individual chat messages.
* Attributes: Chat session, sender, content, timestamp.
* Methods: Send, mark as read.

Notification Class: Manages user notifications.
Attributes: Message content, recipient, read status.
* Methods: Mark as read.