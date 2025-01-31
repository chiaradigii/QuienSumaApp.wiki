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


### Player Class
Represents application users with personal details and game preferences.
* Relationships:
- Related to Location (many-to-one, optional).
- Related to Match through MatchPlayer (many-to-many).
* Attributes: User ID, name, email, gender, date of birth, location, preferred position, profile photo.
* Methods: Calculate age.

### Match Class
Represents football events with logistical details.
* Relationships:
- Related to Location (many-to-one, optional).
- Related to Player through MatchPlayer (many-to-many)
- Related to PositionSlot (one-to-many).
* Attributes: Match type, available slots, date/time, location, gender.
* Methods: Update slots, join, leave.

### Location Class
Stores and manages geographic information.
* Relationships: Related to Player and Match
* Attributes: Address, geolocation.
* Methods: Save and update location.

### PositionSlots Class
Manages the availability of slots per position in a match.
* Relationships: Related to Match (many-to-many)
* Attributes: Position type, total slots, occupied slots.
* Methods: Save changes.

### Chat Session Class
Handles communication between players.
* Relationships: Related to Player (two players per session).
* Methods: get_or_create_session(): Retrieves or creates a chat session between two players.

### Join Request Class
Manages player requests to join matches.
* Relationships: 
- Related to PositionSlot (many-to-one).
- Related to Player (as requester).
* Attributes: Status (pending, accepted, rejected), request date.
* Methods: Accept, reject.

### Message Class 
Represents individual messages sent in a chat session between players.
* Relationships: 
- Belongs to ChatSession (associated with a specific chat session).
- Related to Player (as sender of the message).
* Attributes: Chat session, sender, content, timestamp.
* Methods: Send, mark as read.

### Notification Class
Manages notifications sent to players within the application.
Notifies players about important events related to their activity on the platform, such as request confirmations, messages from other players, or match changes.
* Relationships: Related to Player (as the recipient of the notification).
* Attributes: Message content, recipient, read status, created_at.
* Methods: Mark as read.

# Use Cases
List of use cases:

1. User Registration: CU-CCC-001
2. User Login: CU-CCC-002
3. Match Organization: CU-CCC-003
4. Viewing Upcoming Matches: CU-CCC-004
5. Viewing Organized Matches and Participation: CU-CCC-005
6. Viewing Registered User Profiles: CU-CCC-006
7. Viewing and Editing Profile: CU-CCC-007
8. Communication Between User Profiles: CU-CCC-008
9. Match Cancellation and Match Participation Cancellation: CU-CCC-009

## Use Case - CU-CCC-001: User Registration
### Description
Allows users to create an account on the platform by providing personal information and setting login credentials.

### Pre-condition
The user must not be previously registered on the platform.

### Post-condition
The user has an account created on the platform and can log in with their credentials.

### Primary Actors
User: Player

### Trigger
The user accesses the registration page and initiates the account creation process.

### Main Success Scenario
1. The user navigates to the registration page.
2. The system displays the registration form.
3. The user completes the form with personal information (username, first name, last name, date of birth, gender, email, preferred position, photo, address).
4. The system prompts the user to enter and confirm a password.
5. The user enters and confirms the password.
6. The user submits the registration form.
7. The system validates the entered data.
8. The system creates a new user account and stores the information in the database.
9. The system displays a success message and redirects the user to the login page.

### Alternative Paths
A1. Invalid Email:
a. The system detects that the email is not in a valid format.
b. The system displays an error message indicating that the email is invalid.
c. The user corrects the email and returns to step 6.

A2. Password Does Not Meet Requirements:
a. The system detects that the password does not meet security requirements.
b. The system displays an error message indicating that the password must have at least 8 characters, one uppercase letter, one lowercase letter, one number, and one special character.
c. The user corrects the password and returns to step 6.

A3. User Already Registered:
a. The system detects that the username or email is already registered.
b. The system displays an error message indicating that the username or email is already in use.
c. The user provides a different username or email and returns to step 6.


### Sequence Diagrams - CU-CCC-001

A. Sequence Diagram: Main Success Scenario

![image](https://github.com/user-attachments/assets/05233646-fb9e-466f-a1c7-81cc0503a3b6)

B. Sequence Diagram: Invalid Email (Alternative Path A1)

![image](https://github.com/user-attachments/assets/7ecd824e-173f-494e-8576-ee0903ff75a8)

C. Sequence Diagram: Password Does Not Meet Requirements (Alternative Path A2)

![image](https://github.com/user-attachments/assets/eee1968d-7532-4eb3-b800-2be13d348354)

D. Sequence Diagram: User Already Registered (Alternative Path A3)

![image](https://github.com/user-attachments/assets/16175b04-0f65-4cd6-a6f9-5a59c0ff977b)

## Use Case - CU-CCC-002: User Login
### Description
Allows users to authenticate in the application using their credentials (username and password).

### Pre-condition
The user must have a registered account.

### Post-condition
The user is authenticated and redirected to the main page of the application.

### Primary Actors
User: Player

### Trigger
The user wants to log in and selects the login option in the application.

### Main Success Scenario
1. The user navigates to the login page.
2. The system displays the login form.
3. The user enters their username and password, then submits the form.
4. The system validates the entered credentials.
5. The system authenticates the user.
6. The system redirects the user to the main page of the application.

### Alternative Paths
A1: Invalid Credentials
a. The system detects that the entered credentials are incorrect.
b. The system displays an error message indicating that the username or password is incorrect.
c. The user corrects the credentials and resubmits the form.

Sequence Diagrams - CU-CCC-002
A. Sequence Diagram: Main Success Scenario

![image](https://github.com/user-attachments/assets/94b2bf0b-d191-4a64-ab53-bfc5231bacba)

B. Sequence Diagram: Invalid Credentials (Alternative Path A1)

![image](https://github.com/user-attachments/assets/f27f7013-d436-4c96-bf54-91d2c3c2b8b0)

## Use Case - CU-CCC-003: Match Organization

### Description
Allows users to organize a new football match by specifying details such as the address, date and time, type of football, allowed gender, and required positions.

### Pre-condition
The user must be authenticated.

### Post-condition
The new match is created and stored in the database. The user receives a success notification.

### Primary Actors
User: Player

### Trigger
The user wants to organize a new match and selects the option to create a match.

### Main Success Scenario
1. The user navigates to the match creation page.
2. The system displays the match creation form.
3. The user completes the form with match details and submits it.
4. The system validates the entered data.
5. The system creates or updates the location instance.
6. The system creates a new match instance with the provided details.
7. The system saves the match instance in the database.
8. The system creates the required position slots.
9. The system saves the position slots in the database.
10. The system notifies the user that the match has been successfully created.
11. The system redirects the user to the list of organized matches.

### Alternative Paths
A1: Invalid Data (Date/Time in the Past)
a. The system detects that the entered date/time is in the past.
b. The system displays an error message indicating that the date/time cannot be earlier than the current time.
c. The user corrects the date/time and resubmits the form.

A2: Invalid Address
a. The system is unable to create or update the location instance due to an invalid address.
b. The system displays an error message indicating that the address is invalid.
c. The user corrects the address and resubmits the form.

Sequence Diagrams - CU-CCC-003
A. Sequence Diagram: Main Success Scenario
![image](https://github.com/user-attachments/assets/0e4d76a7-7bb7-4074-af44-ed76966d01f1)

B. Sequence Diagram: Date/Time in the Past (Alternative Path A1)
![image](https://github.com/user-attachments/assets/ad338703-34a4-4618-b71a-8222347fd2eb)

C. Sequence Diagram: Invalid Address (Alternative Path A2)
![image](https://github.com/user-attachments/assets/4735af6d-1752-4fd2-a870-894289347a7f)

## Use Case - CU-CCC-004: Match Viewing

### Description
Allows users to view a list of available matches. Additionally, it enables users to see the locations of matches on a map and filter matches by date and gender.

### Pre-condition
The user must be registered and authenticated.

### Post-condition
The user can view a list of available matches and their locations on a map, as well as apply filters to view specific matches.

### Primary Actors
User: Player

### Trigger
The user selects the option to view available matches in the application.

### Main Success Scenario
1. The user navigates to the match viewing page.
2. The system displays a list of available matches.
3. The user can view the locations of the matches on a map.
4. The user can apply filters by date and gender.
5. The system updates the match list and the map based on the applied filters.
6. The user can select a match to view its details.
7. The system displays the details of the selected match.

### Alternative Paths
A1: No Matches Available
a. The system detects that there are no matches available.
b. The system displays a message indicating that no matches are available at the moment.

Sequence Diagrams - CU-CCC-004
A. Sequence Diagram: Main Success Scenario
![image](https://github.com/user-attachments/assets/c5dd36cd-3d58-4ca4-b764-e36b61335dcf)

B. Sequence Diagram: No Matches Available (Alternative Path A1)
![image](https://github.com/user-attachments/assets/26f9e016-e79f-47ec-b345-162000d45c73)

## Use Case - CU-CCC-005: Viewing Organized and Participating Matches

### Description
Allows users to view a list of matches they have organized and those they are participating in. Users can view details of each match and manage join requests.

### Pre-condition
The user must be registered and authenticated.

### Post-condition
The user can view and manage the matches they have organized and those in which they are participating.

### Primary Actors
User: Player

### Trigger
The user selects the option to view their organized matches and those they are participating in.

### Main Success Scenario
1. The user navigates to their matches page.
2. The system displays a list of matches the user has organized and those they are participating in.
3. The user selects a match to view its details.
4. The system displays the details of the selected match, including location, date and time, type of match, available slots, and join requests.
5. The user can manage join requests for the match (accept or reject requests).

### Alternative Paths
A1: No Matches Organized or Participating
a. The system detects that there are no matches organized by or involving the user.
b. The system displays a message indicating that no matches are available.

Sequence Diagrams - CU-CCC-005
A. Sequence Diagram: Main Success Scenario
![image](https://github.com/user-attachments/assets/aa611f0f-712f-4bbd-b053-6819b2edbaf4)

B. Sequence Diagram: No Matches Available (Alternative Path A1)
![image](https://github.com/user-attachments/assets/597fb6d4-31e1-459f-8346-1bb67c597f2f)

## Use Case - CU-CCC-006: Viewing Registered User Profiles

### Description
Allows users to view a list of all registered players and see detailed profiles of each player.

### Pre-condition
The user must be registered and authenticated.

### Post-condition
The user can view a list of players and the details of any selected player.

### Primary Actors
User: Player

### Trigger
The user selects the option to view the list of registered players.

### Main Success Scenario
1. The user navigates to the available players' page.
2. The system displays a list of registered players.
3. The user searches for a specific player using a search field.
4. The system displays the search results.
5. The user selects a player to view their profile details.
6. The system displays the detailed profile of the selected player, including their photo, name, age, position, gender, and address.
7. The user can initiate a chat with the player directly from their profile.

### Alternative Paths
A1: No Players Available
a. The system detects that there are no registered players available.
b. The system displays a message indicating that no players are available.

Sequence Diagrams - CU-CCC-006
A. Sequence Diagram: Main Success Scenario
![image](https://github.com/user-attachments/assets/eabcdda8-5fd9-4145-89c1-1bdaa4cf4dd4)

B. Sequence Diagram: No Players Available (Alternative Path A1)
![image](https://github.com/user-attachments/assets/2acfd5e4-1c5c-495c-9978-425339965781)


## Use Case - CU-CCC-007: View and Edit Profile

### Description
Allows users to view and edit their profile.

### Pre-condition
The user must be registered and authenticated.

### Post-condition
The user can view their profile and update their information, including their address and password.

### Primary Actors
User: Player

### Trigger
The user selects the user icon in the header to access their profile.

### Main Success Scenario
1. The user clicks on the user icon in the header.
2. The system redirects the user to their profile page.
3. The user selects the option to edit their profile.
4. The system displays the profile editing form.
5. The user updates their information and submits the form.
6. The system validates the provided information.
7. The system saves the changes to the user's profile.
8. The system redirects the user to their updated profile page.

### Alternative Paths
A1: Form Validation Error
a. The system detects errors in the provided information.
b. The system displays error messages to the user.
c. The user corrects the errors and resubmits the form.

A2: User Cancels Profile Editing
a. The user decides not to edit their profile and cancels the operation.
b. The system redirects the user to their profile page without saving changes.

Sequence Diagrams - CU-CCC-007
A. Sequence Diagram: Main Success Scenario
![image](https://github.com/user-attachments/assets/7b7449b8-d68f-4825-b59a-7205d91d818e)

B. Sequence Diagram: User Cancels Profile Editing (Alternative Path A2)

![image](https://github.com/user-attachments/assets/bbead3b2-fa10-44f7-95db-fa032e0db5d4)


## Use Case - CU-CCC-008: Communication Between User Profiles

### Description
Allows users to communicate with each other through a chat system.

### Pre-condition
The user must be registered and authenticated.

### Post-condition
Users can exchange messages in real time.

### Primary Actors
User: Player

### Trigger
The user selects the option to start a chat from another user's profile.

### Main Success Scenario
1. The user selects the option to start a chat from another user's profile.
2. The system redirects the user to the chat page.
3. The user enters a message in the text field.
4. The user sends the message.
5. The system validates the message.
6. The system saves the message in the database.
7. The system displays the message on the chat screen for both users in real time.

### Alternative Paths
A1: Error Sending the Message
a. The system detects an error in the message.
b. The system displays an error message to the user.
c. The user corrects the message and resends it.

Sequence Diagrams - CU-CCC-008
A. Sequence Diagram: Main Success Scenario
![image](https://github.com/user-attachments/assets/08493a19-c035-409b-9feb-dd49cf23c576)

B. Sequence Diagram: Error Sending the Message (Alternative Path A1)
![image](https://github.com/user-attachments/assets/4c9a700c-0b28-4843-a593-5d628e877849)

## Use Case - CU-CCC-009: Match Cancellation and Withdrawal from a Match

### Description
Allows users to cancel matches they have organized or withdraw from matches they have signed up for.

### Pre-condition
The user must be registered and authenticated.

### Post-condition
The match is canceled, or the user's participation is canceled as applicable.

### Primary Actors
User: Player

### Trigger
The user selects the option to cancel a match or withdraw from a match.

### Main Success Scenario
1. The user navigates to their list of matches.
2. The system displays the list of organized and participating matches.
3. The user selects a match from the list.
4. The user chooses to cancel the match or withdraw from participation.
5. The system requests confirmation for the cancellation.
6. The user confirms the cancellation.
7. The system cancels the match or the user's participation.
8. The system updates the match list.

### Alternative Paths
A1: Error Cancelling the Match or Participation
7a. The system detects an error during cancellation.
7b. The system displays an error message to the user.
7c. The user attempts to cancel again.

Sequence Diagrams - CU-CCC-009
A. Sequence Diagram: Main Success Scenario
![image](https://github.com/user-attachments/assets/8bf72537-cf8e-4420-af65-3e102eb09874)

B. Sequence Diagram: Error Cancelling the Match or Participation (Alternative Path A1)
![image](https://github.com/user-attachments/assets/7cfca7c2-7089-4568-a140-48d765eef1b5)
