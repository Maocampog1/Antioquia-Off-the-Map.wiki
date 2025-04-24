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

![c21d57b5-80e4-48b6-a7b9-5ac72d6d91b8](https://github.com/user-attachments/assets/2cc6613e-2e34-48bf-be10-9e138675613e)

# What changed

- The main modification in this sprint was focused on the database layer, where two new tables were added: TravelerCategory and TravelerPost. These tables support new functionalities related to categorizing and displaying posts made by travelers, enhancing the user-generated content capabilities of the system.

- Additionally, visual improvements were implemented by adding the missing logos to the deployment diagram, which contributes to a more professional and cohesive representation of the system's architecture.



## 1.2. Component Diagram

![image](https://github.com/user-attachments/assets/68ec1061-ed13-4f0d-94fd-fad068b60578)


##  What changed
- The main update in this sprint was the alignment of functional requirement names in the component diagram to match those used in the codebase, improving traceability and integration.

- The "Municipality" component was renamed to "Destination" to reflect its broader functionality beyond municipalities, now including experiences, toll cost information, and maps.

- A new page, “De viajero a viajero”, was created to support user-generated travel content. Additionally, some functionalities were redistributed for better cohesion:

- FR06 (user review) was moved from the User module to Destination.

- FR13 (promotion system for less-visited towns) was moved from Statistics to Destination.


## 1.3. Data Model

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

## Main logo

![image](https://github.com/user-attachments/assets/e9995832-8a3b-465b-acd5-d2609e408b38)

## Slogan

![image](https://github.com/user-attachments/assets/1b31e25f-a78c-4d59-a196-bc5ffd299f74)

## Brand identity

![image](https://github.com/user-attachments/assets/a0d0bbca-ddec-4bbe-b58a-1138c6ead5ea)

![image](https://github.com/user-attachments/assets/3565037a-1e3e-403f-8bff-a6daa8726b4c)

![image](https://github.com/user-attachments/assets/f63a5ba3-b97d-4016-9e6d-d9cf8a9933d4)

## Brandkit's link

- https://www.canva.com/design/DAGhY8KihkE/jC5K7QKPYJc-obDBHIWmXQ/edit

# 3. Repository
1. [`requirements.txt`](https://github.com/Maocampog1/Antioquia-Off-the-Map/blob/main/requirements.txt) generated with [`pipreqs`](https://pypi.org/project/pipreqs/) and added optional requirements like django-tailwind[reload].

2. [`README.md`](https://github.com/Maocampog1/Antioquia-Off-the-Map/blob/main/README.md) with running and installation instructions.

3. [`Repository Code Page`](https://github.com/Maocampog1/Antioquia-Off-the-Map) with all the code and commits.

# 4. Video

Link: https://youtu.be/U8uqoV_C1jg?si=DSVYHr2C_gavrMv8


# 5. Project Management
## 5.1. Backlog
![image](https://github.com/user-attachments/assets/c982ccad-c7fe-4ea3-946b-6e9b9e72903f)

Link Backlog: https://github.com/users/Maocampog1/projects/3/views/1

## 5.2. Weekly Meetings

- [Weekly 9: 2025‐04‐1](Weekly9)
- [Weekly 10: 2025‐04‐8](Weekly(10))
- [Weekly 11: 2025‐04‐22](Weekly(11))
- [Weekly 12: 2025‐04‐22](Weekly(12))

## 5.3. Retrospective
- [Retrospective 3](./Retrospective_3)


