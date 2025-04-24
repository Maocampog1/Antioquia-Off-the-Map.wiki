# Table of Contents
- [1. Architecture & Data](#1-architecture--data)
  - [1.1. Deployment Diagram](#11-deployment-diagram)
  - [1.2. Component Diagram](#12-component-diagram)
  - [1.3. Data Model](#13-data-model)
- [2. Corporate Image](#2-corporate-image)
- [3. Repository](#3-repository)
- [4. Video](#4-video)
- [5. Project Management](#5-project-management)
  - [5.1. Backlog](#51-backlog)
  - [5.2. Weekly Meetings](#52-weekly-meetings)
  - [5.3. Retrospective](#53-retrospective)
- [6. Sprint Review](#6-sprint-review)

# 1. Architecture & Data
## 1.1. Deployment Diagram
[Improve your Deployment Diagram by considering the requirements of this sprint. This diagram
illustrates the integration of various system elements, including software, hardware, and networks, to
achieve the necessary functionality. Use draw.io, GenMyModel (or similar), ensuring strict adherence to
the graphical notation standards of UML. For each node, detail the technologies to be used, including
names and, if applicable, versions of those technologies. Indicate explicitly (with text or in the diagram
itself) what changes were made (if any).]
![despliegue2 0](https://github.com/user-attachments/assets/43345b73-87b5-4ed8-b8d9-4859a1c58e96)


## 1.2. Component Diagram
[Improve your Component Diagram by considering the requirements of this sprint. This diagram depicts
the software modules and their dependency relationships. Enhance the diagram by including a general
architectural overview and providing descriptions for each module. Remember that the implementation
view should highlight the project's integration aspects. Develop this diagram using draw.io, GenMyModel
(or similar) while adhering to the graphical notation rules of UML. Indicate explicitly (with text or in the
diagram itself) what changes were made (if any).]

## 1.3. Data Model
[Improve your Relational Database Model (RDS). This diagram should be designed using
Universidad EAFIT Página 1 / 3
GenMyModel and adhere to the graphical notation rules for RDSs. Accompany the model with a data
dictionary in which all elements of the data model are listed and briefly described. Indicate explicitly
(with text or in the diagram itself) what changes were made (if any).]
![image](https://github.com/user-attachments/assets/18ae3bd5-2571-43ab-8d77-79d99d44b416)

##  What changed

- Eliminated fields profile_picture and preferences from table User, because we are now using the dfault django user system.
- Changed the comment field type; from Varchar, to Text field, and the image field is now created_at with datetime field.
- Created table TravelerCategory, with id as primary key, and the field name (type varchar(50)).
- Created table TravelerCategory_has_TravelerPost. Is a table for a many to many relation, between TravelerCategory and TravelerPost.
- Created table TravelerPost. With the fields id as primary key, user, as a foreign key from the table user, title  (type Varchar(200)), content (type Text(300), image (type image), image2 (type image), image3 (type image), created_at (type datetime), and municipality as a foreign key from the table municipality.

---

##  Data dictionary

###  User

| #  | Column   | Data type | Description                                      |
|----|----------|-----------|--------------------------------------------------|
| 1  | id       | int       | Unique identifier of the user.                   |
| 2  | name     | varchar   | Name of the user.                                |
| 3  | email    | varchar   | Used for login and communication.                |
| 4  | password | varchar   | Hashed password, not stored as plain-text.       |

---

###  Municipality

| #  | Column      | Data type | Description                                  |
|----|-------------|-----------|----------------------------------------------|
| 1  | id          | int       | Unique municipality identifier.              |
| 2  | name        | varchar   | Name of the municipality.                    |
| 3  | description | varchar   | Description of the municipality.             |
| 4  | category    | varchar   | Category (legacy field, now many-to-many).   |
| 5  | location    | varchar   | Geographical region in Antioquia.            |
| 6  | image       | varchar   | Cover image URL.                             |

---

###  Municipality_has_Category

| #  | Column          | Data type | Description                |
|----|------------------|-----------|----------------------------|
| 1  | Municipality_id  | int       | FK to Municipality.        |
| 2  | Category_id      | int       | FK to Category.            |

---

###  Category

| #  | Column | Data type | Description              |
|----|--------|-----------|--------------------------|
| 1  | id     | int       | Unique category ID.      |
| 2  | name   | varchar   | Category name (e.g. Rural, Adventure). |

---

###  Event

| #  | Column        | Data type | Description                          |
|----|----------------|-----------|--------------------------------------|
| 1  | id            | int       | Unique event ID.                     |
| 2  | name          | varchar   | Name of the event.                   |
| 3  | date          | date      | Event date.                          |
| 4  | location      | varchar   | Place within the municipality.       |
| 5  | description   | varchar   | Event details.                       |
| 6  | event_type    | varchar   | Event category.                      |
| 7  | Municipality_id | int     | FK to Municipality.                  |

---

###  Restaurant

| #  | Column        | Data type | Description                      |
|----|---------------|-----------|----------------------------------|
| 1  | id            | int       | Unique restaurant ID.            |
| 2  | name          | varchar   | Name of the restaurant.          |
| 3  | location      | varchar   | Location inside the municipality.|
| 4  | price_range   | varchar   | Price range ($ - $$$).           |
| 5  | cuisine_type  | varchar   | Type of cuisine served.          |
| 6  | contact_info  | varchar   | Phone, email, or web link.       |
| 7  | Municipality_id | int     | FK to Municipality.              |

---

###  Accommodation

| #  | Column              | Data type | Description                          |
|----|---------------------|-----------|--------------------------------------|
| 1  | id                  | int       | Unique accommodation ID.             |
| 2  | name                | varchar   | Accommodation name.                  |
| 3  | address             | varchar   | Address of the lodging.              |
| 4  | accommodation_type  | varchar   | Hotel, hostel, rural, etc.           |
| 5  | website             | varchar   | Website link.                        |
| 6  | Municipality_id     | int       | FK to Municipality.                  |

---

###  Activity

| #  | Column        | Data type | Description                        |
|----|---------------|-----------|------------------------------------|
| 1  | id            | int       | Unique activity ID.                |
| 2  | name          | varchar   | Activity name.                     |
| 3  | image         | varchar   | Visual representation.             |
| 4  | description   | varchar   | Details of the activity.           |
| 5  | Municipality_id | int     | FK to Municipality.                |

---

###  Toll

| #  | Column        | Data type | Description                        |
|----|---------------|-----------|------------------------------------|
| 1  | id            | int       | Unique toll ID.                    |
| 2  | description   | varchar   | Description or location of toll.  |
| 3  | Municipality_id | int     | FK to Municipality.                |

---

###  Review

| #  | Column        | Data type | Description                       |
|----|---------------|-----------|-----------------------------------|
| 1  | id            | int       | Unique review ID.                 |
| 2  | rating        | int       | Rating score (1 to 5).            |
| 3  | comment       | varchar   | Short review from user.           |
| 4  | created_at    | datetime  | Timestamp of review.              |
| 5  | Municipality_id | int     | FK to Municipality.               |
| 6  | User_id       | int       | FK to User.                       |

---

###  TravelerPost

| #  | Column         | Data type | Description                       |
|----|----------------|-----------|-----------------------------------|
| 1  | id             | int       | Unique post ID.                   |
| 2  | user           | int       | FK to User.                       |
| 3  | title          | varchar   | Title of the post.                |
| 4  | content        | text      | Main content of the post.         |
| 5  | image/image2/3 | varchar   | Attached images.                  |
| 6  | created_at     | datetime  | Creation timestamp.               |
| 7  | Municipality_id | int      | FK to Municipality.               |

---

###  TravelerCategory

| #  | Column | Data type | Description                 |
|----|--------|-----------|-----------------------------|
| 1  | id     | int       | Unique category ID.         |
| 2  | name   | varchar   | Category name (e.g. Foodie).|

---

###  TravelerCategory_has_TravelerPost

| #  | Column              | Data type | Description                  |
|----|----------------------|-----------|------------------------------|
| 1  | TravelerCategory_id  | int       | FK to TravelerCategory.      |
| 2  | TravelerPost_id      | int       | FK to TravelerPost.          |

---

###  Report

| #  | Column      | Data type | Description                      |
|----|-------------|-----------|----------------------------------|
| 1  | id          | int       | Unique report ID.                |
| 2  | report_type | varchar   | Type of issue flagged.           |
| 3  | status      | varchar   | Status of the report.            |
| 4  | User_id     | int       | FK to User who made the report.  |


# 2. Corporate Image
[Present the elements that determine the identity of your brand (project). Submit the Logo (it can be an
isotype, logotype, logo, etc.), the Slogan, and screenshots of the main interfaces of the product in which it
is evident that the elements of your brand identity are already integrated].

# 3. Repository
[Update the GitHub repository with commits from each team member. Ensure that each commit includes
descriptive and clear comments.
In the requirements.txt file, list all required libraries that need to be installed before executing the
program.
In the README file, include instructions for running the program, along with any necessary commands
and their respective parameters.]

# 4. Video
Add the link to the video, ensuring access (YouTube, Vimeo).
- All members must appear at some point in the video.
- Length of the video: 00:04:00 to 00:05:00 minutes.

Link: https://youtu.be/U8uqoV_C1jg?si=DSVYHr2C_gavrMv8

### Video structure:
1. Pitch, presented by ONE of the members [00:01:00 minute].
   - Team members
   - Project name
   - Problem
   - Solution
   - Where you are and where you want to go.
2. Brief explanation (but not reading) of the requirements addressed for this delivery [00:01:00
minute].
3. Evidence of compliance with planned requirements for this iteration [00:02:00 minutes].
4. Evidence of the Product Owner's and/or potential users' perceptions [00:01:00 minutes].

# 5. Project Management
## 5.1. Backlog
[Requirements in the requested structure and with acceptance criteria, updated status, tasks and
responsible individuals.]
![image](https://github.com/user-attachments/assets/c982ccad-c7fe-4ea3-946b-6e9b9e72903f)

Link Backlog: https://github.com/users/Maocampog1/projects/3/views/1

## 5.2. Weekly Meetings
[Record weekly meetings (each student should answer: What did you do last week? What are you going
to do this week? Are there any obstacles in the way?). Meetings with the Product Owner must be
recorded. Follow-up activities with project managers should be participated in and recorded.]

- [Weekly 9: 2025‐04‐1](Weekly9)
- [Weekly 10: 2025‐04‐8](Weekly(10))
- [Weekly 11: 2025‐04‐22](Weekly(11))
- [Weekly 12: 2025‐04‐22](Weekly(12))

## 5.3. Retrospective
[Record Sprint Retrospective after the Sprint Review. Answer the questions: What should we continue to
do (best practices)? What should we start doing (process improvements)? What should we stop doing
(process problems and bottlenecks)?]
- [Retrospective 3](./Retrospective_3)


