# Table of Contents
1. [Project requirements](#project-requirements)  
2. [Infographic](#infographic)  
3. [System design](#system-design)  
   3.1. [Deployment View](#deployment-view)  
   3.2. [Implementation View](#implementation-view)  
   3.3. [Data Model](#data-model)  
4. [Usability analysis](#usability-analysis)  
5. [Future work](#future-work)  
6. [Repository](#repository)  
7. [Video](#video)  
8. [Project management](#project-management)  
   8.1. [Backlog](#backlog)  
   8.2. [Weekly Meetings](#weekly-meetings)  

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

---

## Infographic

*Infographic*

---

## System design

### Deployment View
*Deployment diagram*

### Implementation View
*Component diagram*

### Data Model
*Data diagram*

---

## Usability analysis

| Comment/Observation | Possible improvement actions | Improvement implementation |
|----------------------|------------------------------|-----------------------------|
| "I can't use the app since I don't speak English" | Add translation strings for Spanish | No |
| "I don't understand what to do when I register..." | Add clearer instructions at the prompt, add a call to action that invites the user to enter something and add the home page to the top navigation bar. | Yes |
| "I can't add exact quantities of what I have" | Add the possibility to easily manage the quantities of the ingredients | Yes |
| "If I add things that are not food to the kitchen..." | Configure the model to be more accurate with the ingredients and verify that it is food or not. | No |
| "In some cases, it may not be obvious..." | Add a "Generate Recipe" section to the main menu in addition to the logo redirect | Yes |
| "If the ingredient list is already too long..." | Sort the ingredients in descending order by time | Yes |

---

## Future work

- A more optimal pre-trained model of recipe generation can be implemented.
- Allow users to mark recipes or ingredients as favorites.
- Improve UX/UI for a branded experience, with better guidance and information.
- Implement advanced and accurate analytics using behavioral algorithms.
- Translate the platform to different languages.
- Use the last kitchen update timestamp to schedule reminders.

---

## Repository

- `requirements.txt`: generated with the pipreqs package.  
- `README.md`: contains installation instructions.

---

## Video

[Watch the video](https://www.youtube.com/watch?v=dQw4w9WgXcQ)

---

## Project management

### Backlog
- [Sprint backlog](https://github.com/users/alejoriosm04/projects/1/views/3?filterQuery=iteration%3A%22Iteration+4%22)

### Weekly Meetings
- Weekly 12: 2024-04-23  
- Weekly 13: 2024-05-02  
- Weekly 14: 2024-05-07  
- Weekly 15: 2024-05-14  
