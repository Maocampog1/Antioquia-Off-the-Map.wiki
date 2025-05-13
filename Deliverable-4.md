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

| Requirement identifier | Requirement | Developed |
|------------------------|-------------|-----------|
| FR01 | The system shall provide the user with the ability to search for the municipality of their choice. | Yes |
| FR02 | If the user enters the list site, the system shall provide them with the ability to see a municipality list. | Yes |
| FR03 | If the user enters the municipality page, the system shall provide them with the ability to see detailed information about the location. | Yes |
| FR04 | The system shall provide the user with the ability to access an interactive map with vehicular route. | Yes |
| FR05 | The system shall provide the user with the ability to view a calendar of events where the main festivals of the municipality can be seen. | Yes |
| FR06 | The system should provide the user with the ability to leave a review of their experiences in a municipality. | Yes |
| FR07 | The system should provide the user with the ability to rate the municipalities they have visited. | Yes |
| FR08 | The system should provide the user with the ability to upload photos, experiences, and travel tips. | Yes |
| FR09 | The system should show the user an IA based suggestions based on user preferences and past searches. | In progress |
| FR10 | The system shall provide the user with the ability to search experiences for each municipality, including accommodation, dining, and activities. | Yes |
| FR11 | The system should provide the user with the ability to create an account and log in to access personalized features. | Yes |
| FR12 | The system should provide the user with the ability to register an account to access the web page. | Yes |
| FR13 | The system should show the less searched municipalities. | Yes |
| FR14 | The system should provide the user with the ability to apply filters to search municipalities based on their preferences. | Yes |
| FR15 | If the user accesses the municipality page, then the system should provide a list of hotels, hostels, and rural lodgings, each with a direct link to an external booking or information page. | Yes |
| FR16 | The system should use a moderation system to prevent spam and inappropriate text content. | In progress |
| FR17 | The system should provide the user with the ability to suggest new destinations or update existing information. | No |
| FR18 | The system should provide the user with the ability to list toll fees along different travel routes. | Yes |
| FR19 | The system could provide the user with the ability to save destinations for future reference. | Yes |
| FR20 | The system could provide the user with the ability to create and save personalized travel plans based on destinations, events, and accommodations. | No |
| FR21 | The system could provide the user with the ability to submit requests for missing features or provide feedback. | No |
| FR22 | The system could provide a ranking badge system to reward active users based on contributions, reviews, and interactions. | No |
| FR23 | The system could provide a ranking badge system to reward active users based on contributions, reviews, and interactions. | No |
| FR24 | The system could provide the user with the ability to access his user profile. | In progress |


# System design

## Deployment View
%3CmxGraphModel%3E%3Croot%3E%3CmxCell%20id%3D%220%22%2F%3E%3CmxCell%20id%3D%221%22%20parent%3D%220%22%2F%3E%3CmxCell%20id%3D%222%22%20value%3D%22HTTP%22%20style%3D%22text%3Bhtml%3D1%3Balign%3Dcenter%3BverticalAlign%3Dmiddle%3Bresizable%3D0%3Bpoints%3D%5B%5D%3Bautosize%3D1%3BstrokeColor%3Dnone%3BfillColor%3Dnone%3BfontSize%3D11%3B%22%20vertex%3D%221%22%20parent%3D%221%22%3E%3CmxGeometry%20x%3D%22-240%22%20y%3D%22310%22%20width%3D%2250%22%20height%3D%2230%22%20as%3D%22geometry%22%2F%3E%3C%2FmxCell%3E%3C%2Froot%3E%3C%2FmxGraphModel%3E
Deployment Diagram illustrating how the different elements of the system (physical product, software, hardware, networks) are integrated to provide the required functionality.
Include the technologies used, including names and, if applicable, versions of those technologies.
This diagram must respect the rules of the graphical notation of UML.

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