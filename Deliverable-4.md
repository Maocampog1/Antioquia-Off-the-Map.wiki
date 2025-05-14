# Table of Contents
1. [Project requirements](#project-requirements)  
2. [System design](#system-design)  
   2.1. [Deployment View](#deployment-view)  
   2.2. [Implementation View](#implementation-view)  
   2.3. [Data Model](#data-model)  
3. [Usability analysis](#usability-analysis)  
4. [Repository](#repository)  
5. [Video](#video)  
6. [Project management](#project-management)  
   6.1. [Backlog](#backlog)  
   6.2. [Weekly Meetings](#weekly-meetings)  
   6.3. [Retrospective](#retrospective)  
7. [Sprint Review](#sprint-review)

---
## Project requirements

| Requirement identifier | Requirement Description                                                                                                          | Developed (Yes / No) | Sprint     |
|------------------------|----------------------------------------------------------------------------------------------------------------------------------|----------------------|------------|
| FR01                   | The system shall provide the user with the ability to search for the municipality of their choice.                               | Yes                  | Sprint 1   |
| FR02                   | If the user enters the list site, the system shall provide them with the ability to see a municipality list.                    | Yes                  | Sprint 1   |
| FR03                   | If the user enters the municipality page, the system shall provide them with the ability to see detailed information.            | Yes                  | Sprint 1   |
| FR04                   | The system shall provide the user with the ability to access an interactive map with vehicular route.                            | Yes                  | Sprint 2   |
| FR05                   | The system shall provide the user with the ability to view a calendar of events with main festivals.                             | Yes                  | Sprint 1   |
| FR06                   | The system should provide the user with the ability to leave a review of their experiences.                                       | Yes                  | Sprint 3   |
| FR07                   | The system should provide the user with the ability to rate the municipalities they have visited.                                | No                   | ---        |
| FR08                   | The system should provide the user with the ability to upload photos, experiences, and travel tips.                              | Yes                  | Sprint 3   |
| FR09                   | The system should show the user an AI based suggestions based on user preferences and past searches.                             | No                   | ---        |
| FR10                   | The system shall provide the user with the ability to search experiences including accommodation, dining, and activities.        | Yes                  | Sprint 2   |
| FR11                   | The system should provide the user with the ability to create an account and log in to access personalized features.             | Yes                  | Sprint 3   |
| FR12                   | The system should provide the user with the ability to register an account to access the web page.                               | Yes                  | Sprint 3   |
| FR13                   | The system should show the less searched municipalities.                                                                         | Yes                  | Sprint 3   |
| FR14                   | The system should provide the user with the ability to apply filters to search municipalities based on preferences.              | Yes                  | Sprint 2   |
| FR15                   | The system should provide a list of hotels, hostels, and rural lodgings with external booking links.                             | Yes                  | Sprint 2   |
| FR16                   | The system should use a moderation system to prevent spam and inappropriate text content.                                        | Yes                  | Sprint 4   |
| FR17                   | The system should provide the user with the ability to suggest new destinations or update existing information.                  | No                   | ---        |
| FR18                   | The system should provide the user with the ability to list toll fees along different travel routes.                             | Yes                  | Sprint 2   |
| FR19                   | The system could provide the user with the ability to save destinations for future reference.                                    | Yes                  | Sprint 4   |
| FR20                   | The system could provide the user with the ability to create and save personalized travel plans.                                 | No                   | ---        |
| FR21                   | The system could provide the user with the ability to submit requests for missing features or provide feedback.                  | No                   | ---        |
| FR22                   | The system could provide a ranking badge system to reward active users based on contributions, reviews, and interactions.        | No                   | ---        |
| FR23                   | The system could provide a ranking badge system to reward active users based on contributions, reviews, and interactions.        | No                   | ---        |
| FR24                   | The system could provide the user with the ability to access his user profile.                                                   | Yes                  | Sprint 4   |

# System design

## Deployment View
![deployment drawio (1)](https://github.com/user-attachments/assets/90069329-5f0c-42a4-a8cd-7b1f6e0192c3)

## What changed


- We removed the tables that were no longer used.

- We changed the deployment platform from GCP to AWS.

- We updated the libraries used in the project.

- We corrected the names of the database tables to match the actual implementation.

## Implementation View

![Diagrama sin título drawio](https://github.com/user-attachments/assets/424a97d0-897d-473c-ab9e-2f15fd27c821)

# What changed
- The statistics app was removed from the component diagram because it was never used.
- The FR09: Personalized Recommendations requirement was later added to the destinations app.

- The FR16: Moderation System, which handles content censorship, was also added to the destinations app.

- The FR24: User Profile requirement was implemented in the user app.

- The FR19: Favorites System was implemented in the destinations app.

## Data Model

Data Model of your software. It is suggested to make a standardized relational model.

# Usability analysis

Perform a usability analysis of the solution. Capture information of two or three users interacting with the solution and fill in the following table.

| Comment / Observation                                                                                               | Possible improvement action                                                                                  | Improvement implementation (Yes / No) |
| ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ | ------------------------------------- |
| Users do not easily notice there is more content on the home page due to the long scroll.                           | Reduce scroll length and add a visual cue (arrow, text) inviting users to continue exploring.                | -------                               |
| The contrast between text and background makes it hard to read in some sections.                                    | Improve contrast by revising the color palette and applying WCAG standards.                                  | ----------                         |
| Buttons have inconsistent styles, which creates visual confusion for users.                                         | Standardize button design (color, shape, typography) following a consistent style guide.                     | ---------                        |
| Users did not clearly understand the value proposition or the problem being solved when navigating or during demos. | Highlight the problem being addressed and the solution provided from the home page and in all presentations. | ---                                   |
| During user testing, it was noted that the toll module presents information in a way that does not stand out.       | Redesign the toll module to highlight key information such as costs and routes.                              | ------------                          |
| Users were unsure if the AI module is necessary or adds real value to the experience.                               | Evaluate the actual utility of the AI feature through user testing before implementing it.                   | ------------                          |
| Login and registration features are needed to allow users to post reviews and generate content.                     | Implement user authentication (login and registration) to enable these features.                             | ------------                          |


# Repository

1. [`requirements.txt`](https://github.com/Maocampog1/Antioquia-Off-the-Map/blob/main/requirements.txt) generated with [`pipreqs`](https://pypi.org/project/pipreqs/) and added optional requirements like django-tailwind[reload].

2. [`README.md`](https://github.com/Maocampog1/Antioquia-Off-the-Map/blob/main/README.md) with running and installation instructions.

3. [`Repository Code Page`](https://github.com/Maocampog1/Antioquia-Off-the-Map) with all the code and commits.

# Video

Add the link to the video, ensuring access (YouTube, Vimeo).
All members must appear at some point in the video.
Length of the video: Between 00:04:00 and 00:05:00 minutes.

Video structure:

1. Pitch, presented by ONE of the members \[00:01:00 minutes].

   * Team members
   * Project name
   * Problem
   * Solution
2. Evidence of the application's operation, highlighting the most important functionalities \[00:03:00 minutes].
3. Evidence of the Product Owner's and/or potential users' perceptions \[00:01:00 minutes].

# Project management

## Backlog

Link Backlog: https://github.com/users/Maocampog1/projects/3/views/1

## Weekly Meetings

- [Weekly 13: 2025‐04‐29](Weekly-13)
- [Weekly 14: 2025‐05‐06](Weekly-14)
- [Weekly 15: 2025‐05‐13](Weekly-15)

## Retrospective

- [Retrospective 4](./Retrospective_4)


# Sprint Review

1. [Elevator pitch IV](Elevator-Pitch-4)
2. Demo of functionality by member, they must be the most representative of the problem.
   Deployed application.
   Present the requirements developed for this Sprint, remembering that they must be those of greatest value to the final product.