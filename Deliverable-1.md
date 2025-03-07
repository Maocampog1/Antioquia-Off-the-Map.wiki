# Deliverable 1: Project Definition and Software Requirements

## Table of Contents
1. [Introduction](#introduction)  
   - [1.1 Purpose](#11-purpose)  
   - [1.2 Scope](#12-scope)  
   - [1.3 Product Overview](#13-product-overview)  
     - [1.3.1 Product Perspective](#131-product-perspective)  
     - [1.3.2 Product Functions](#132-product-functions)  
     - [1.3.3 User Characteristics](#133-user-characteristics)  
     - [1.3.4 Limitations](#134-limitations)  
   - [1.4 Definitions](#14-definitions)  

2. [References](#references)  

3. [Specific Requirements](#specific-requirements)  
   - [3.1 External Interfaces](#31-external-interfaces)  
   - [3.2 Functions](#32-functions)  
   - [3.3 Usability Requirements](#33-usability-requirements)  
   - [3.4 Performance Requirements](#34-performance-requirements)  
   - [3.5 Logical Database Requirements](#35-logical-database-requirements)  
   - [3.6 Design Constraints](#36-design-constraints)  

4. [Video](#video)  

5. [Project Management](#project-management)  

---

## 1. Introduction  
### 1.1 Purpose  
The purpose of the "Antioquia Off the Map" project is to address the lack of visibility and promotion for municipalities in Antioquia that have significant tourism potential but remain overshadowed by more popular destinations like Medellín, Guatapé, and Jardín. This issue often results in unequal tourism distribution, limited economic growth for local communities, and missed opportunities for travelers to explore authentic cultural and natural experiences. "Antioquia Off the Map" was conceived to offer a solution by providing a centralized web application that highlights these lesser-known towns, offering detailed information on routes, accommodations, restaurants, and events. The project aims to promote equitable tourism development, support local economies, and inspire travelers to discover the hidden gems of Antioquia.

### 1.2 Scope  
We will develop a web application named "Antioquia Off the Map", a web application to promote tourism in lesser-known municipalities of Antioquia. The software will include:
- Municipalities List: Categorized destinations for easy browsing.
- Detailed Municipality Pages: Comprehensive info on attractions, accommodations, and local traditions.
- Interactive Maps: Detailed routes and transport options.
- Events Calendar: Local festivals and events.
- User Reviews & Ratings: Community-driven reviews for destinations and services.
The web application aims to promote equitable tourism, support local economies, and inspire travelers to explore hidden gems in Antioquia. 

### 1.3 Product Overview  
#### 1.3.1 Product Perspective  

"Antioquia Off the Map" is a web application designed to centralize information about tourist destinations in Antioquia, focusing on lesser-known municipalities. As a standalone product, it operates independently, relying on modern web browsers for optimal performance.
Developed using the Django web framework with Python, the application integrates frontend and backend functionalities seamlessly. It utilizes SQLite as its database for efficient data management and incorporates external APIs for interactive maps and geolocation services.
The core functionality of "Antioquia Off the Map" focuses on connecting travelers with hidden destinations by providing information on accommodations, routes, and local events. Through an intuitive interface, users can discover, learn about, and share unique experiences in Antioquia’s lesser-known municipalities. In this way, the application promotes more equitable tourism, preventing overcrowding in popular destinations and fostering the development of other regions.


#### 1.3.2 Product Functions  
The web application will:

- Centralize information about tourist destinations in Antioquia.

- Provide interactive maps with detailed routes.

- Allow users to search for destinations and view detailed municipality pages.

- Enable user-generated content, including reviews, photos, and travel tips.

- Offer personalized travel recommendations based on user preferences.

- Highlight local events and festivals through an integrated calendar. 

#### 1.3.3 User Characteristics  
Our target users are:
- Tourists:
Individuals interested in exploring authentic and lesser-known destinations in Antioquia.
Travelers seeking cultural, gastronomic, and natural experiences beyond popular tourist spots like Medellín or Guatapé.

- Families and Groups:
 Families or groups of friends looking for rural tourism experiences and safe, family-friendly destinations.

- Backpackers and Adventure Seekers:
 Travelers who prefer off-the-beaten-path destinations and are interested in hiking, nature, and local culture.
 
#### 1.3.4 Limitations  
In developing the "Antioquia Off the Map" app, several limitations and quality requirements must be considered to ensure its effective performance, security, and accessibility. Below are the key factors that will guide the app's development and help mitigate potential issues.

Limitations for 'Antioquia Off the Map'

a. Regulatory Policies:
The app must adhere to data privacy regulations, which may restrict certain features or functionalities. Compliance with these policies ensures user data is protected.

b. Hardware Limitations:
Performance may be affected by users' hardware capabilities, particularly in rural areas with limited connectivity. Older devices may struggle with demanding features, such as interactive maps or high-resolution images, leading to slower performance.

c. Integration with External Platforms:
The app's integration with external services, such as mapping systems or social networks, could be limited by their respective API constraints. For instance, services like Google Maps may impose usage quotas, which could restrict the number of location requests. Social media platforms may also limit data sharing and access, which could affect the integration of user-generated content.

d. Parallel Operation:
During high-traffic periods, such as the Flower Festival or the Christmas season, simultaneous user access may challenge the app's scalability. This could lead to slower response times or potential outages if the system is overloaded.

e. Control Functions:
Real-time updates, such as route availability and event schedules, require timely synchronization with external data sources. Delays in updating this information could lead to inaccuracies, impacting user experience and decision-making.

f. Signal Handshake Protocols:
Signal protocols like XON-XOFF or ACK-NACK may be impacted by network congestion or synchronization problems. In areas with weak mobile coverage or public Wi-Fi network issues, communication delays or data loss could disrupt app performance.

g. Quality Requirements
The web application must be reliable, and scalable, necessitating regular testing and optimization. Given the interactive nature of the web application, quality control is crucial to moderate user-generated content. This ensures that information remains accurate and relevant, preventing misunderstandings and maintaining trust.

h. Criticality of the Application
The app's success depends on providing accurate and fast tourist information while safeguarding user data.

i. Safety and Security Considerations
Basic security measures, such as encryption and secure authentication, must be implemented to protect user data. While the web application doesn’t handle highly sensitive data, the registration system will collect personal information, and it is critical to ensure the privacy and security of that data.

j.Physical/Mental Considerations
While not a fully inclusive web application, the app should prioritize user-friendly design to ensure intuitive navigation. Basic accessibility features will help users easily find relevant information and enjoy a seamless experience.

### 1.4 Definitions  
| **Term**                  | **Definition**                                                                 |
|---------------------------|-------------------------------------------------------------------------------|
| **ACK-NACK**              | Acknowledgment (ACK) and Negative Acknowledgment (NACK). Protocols used in data communication to confirm or reject the receipt of data packets. |
| **API**                   | Application Programming Interface. A set of protocols for integrating software applications. |
| **Backend**               | The server-side part of the application that handles data processing, storage, and business logic. |
| **Frontend**              | The client-side part of the application that users interact with directly, including the user interface (UI) and user experience (UX). |
| **Google Maps**           | A web mapping service developed by Google, used for geolocation, route planning, and interactive maps. |
| **GPS**                   | Global Positioning System. A satellite-based technology used for geolocation and mapping. |
| **Municipality**          | A local administrative division in Antioquia, Colombia, with unique cultural, natural, and tourist attractions. |
| **Scalability**           | The ability of a system or application to handle increased workload or user demand efficiently without compromising performance. |
| **SEO**                   | Search Engine Optimization. Techniques to improve the web application’s visibility and ranking on search engines like Google. |
| **UI/UX**                 | User Interface/User Experience. Refers to the design, layout, and usability of the web application, ensuring a smooth and intuitive experience for users. |
| **User-Generated Content**| Content (e.g., photos, reviews, tips) created and shared by users on the web application, enhancing community engagement and trust. |
| **XON-XOFF**              | A flow control protocol used in data communication to manage the transmission of data between devices, preventing data overflow. |
| **Tourism in Antioquia**  | Refers to the activities, services, and infrastructure related to travel and exploration in the department of Antioquia, Colombia, including cultural, natural, and gastronomic attractions. |

---

## 2. References  

The following sources provide supporting data and insights for the development of "Antioquia Off the Map":

- Secretaría de Turismo Antioquia. (n.d.). Intelligence Tourism System of Antioquia (SITA). Retrieved from [Secretaría de Turismo Antioquia](https://secretaria.turismoantioquia.travel/wp-content/uploads/2023/12/1.Preferencias-de-viaje-de-los-turistas-en-Antioquia-1.pdf).

This source provides insights into the current tourism infrastructure and data management systems in Antioquia.

- Antioquia Es Mágica. (2023). Well-being - Antioquia es Mágica. Retrieved from [Turismo Antioquia](https://turismoantioquia.travel/).

A similar web application to our project but with a different focus, offering inspiration for design and functionality.

- Viajes Comfama. (2021). Tourism and Ecotourism in Antioquia | Destinations in Antioquia. Retrieved from [Viajes Comfama](https://www.viajescomfama.com/destinos/antioquia).

This source highlights popular and lesser-known destinations in Antioquia, providing valuable data for our web application.

- Tripadvisor. (n.d.). Tourism Attractions in Antioquia. Retrieved from [Tripadvisor](https://www.tripadvisor.co/Attractions-g2437756-Activities-Antioquia_Department.html).

A well-known web application for tourism reviews and recommendations, offering insights into user preferences and expectations.

- User Survey Data. (2025). Independent Survey on Travel Preferences in Antioquia. Conducted via Google Forms.
This survey gathered insights from potential users regarding their travel preferences and challenges when exploring lesser-known destinations in Antioquia. The data played a key role in defining the software requirements. [Survey Link](https://docs.google.com/forms/d/e/1FAIpQLSeG-otfH4Xg_EMV24lSOTRDYiXLcRzfgicI89iL1_br1GX8Kw/viewform?usp=sharing).  
 
---

## 3. Specific Requirements  
### 3.1 External Interfaces 

| **Item Name**                                | **Purpose Description**                                     | **Source of Input or Destination of Output**                    | **Valid Range, Accuracy, and/or Tolerance**      | **Units of Measure**    | **Response Time**             | **Relationships with Other Inputs/Outputs**               | **Screen Formats/Organization**            | **Window Formats/Organization** | **Data Formats** | **Command Formats**  | **Confirmation Messages**                          |
|----------------------------------------------|------------------------------------------------------------|----------------------------------------------------------------|--------------------------------------------------|-------------------------|--------------------------------|-----------------------------------------------------------|-------------------------------------------|---------------------------------|-----------------|----------------------|---------------------------------------------------|
| **Municipality Search Interface**           | Allows users to search for municipalities by name or category | Input from the web; output to the user                      | Valid text with registered municipality names    | Text                    | Real-time                      | Related to the municipality list interface              | Search bar with suggested results         | Integrated into the top bar     | JSON            | HTTP GET request     | "Municipality found successfully" (Optional)     |
| **Municipality List Interface**             | Displays a list of available municipalities                  | Input from database; output to the user                     | Complete and updated list of municipalities      | Text                    | Real-time                      | Related to search and municipality pages                | Dropdown list with names and categories   | Integrated into the main page   | JSON, SQLite    | HTTP GET request     | "List loaded successfully" (Optional)           |
| **Detailed Information Interface**          | Displays detailed information about each municipality        | Input from database; output to the user                     | Structured and accurate data                     | Text, images, links     | Real-time                      | Related to search, maps, and accommodations           | Individual pages per municipality         | Full-window display             | JSON            | HTTP GET request     | "Information loaded successfully"               |
| **Interactive Maps Interface**              | Displays routes, points of interest                          | Input from Google Maps API; output to the user              | Geospatial data                                 | GPS coordinates         | Real-time                      | Related to detailed information and routes             | Interactive map with markers and routes  | Integrated into municipality page | JSON            | HTTP GET request     | "Map loaded successfully" (Optional)           |
| **Reviews and Ratings Interface**           | Allows users to leave reviews and ratings                    | User input; stored in database                             | Validated text and images                        | Stars (1-5), text       | Immediate upon submission       | Related to detailed information and rankings          | Comments section with stars and text      | Integrated into municipality page | JSON, SQL       | HTTP request         | "Review submitted successfully" (Optional)      |
| **Itinerary Generation Interface**          | Allows users to create and save travel plans                 | User input; stored in database                             | Custom list based on destinations and dates      | Dates, text             | Real-time                      | Related to event information and accommodations       | Itinerary section with customization options | Pop-up modal on the web        | JSON            | HTTP request         | "Itinerary saved successfully" (Optional)      |
| **Events and Festivals Interface**          | Displays local events and festivals                          | Input from database and local organizers                   | Events corresponding to their municipalities      | Dates, text, images     | Real-time                      | Related to detailed information and maps              | Interactive calendar with featured events  | Dedicated page per municipality  | JSON            | HTTP GET request     | "Events loaded successfully" (Optional)        |
| **Content Moderation Interface**            | Reviews and removes inappropriate content                    | Input from moderation system; output to database           | Validated text, images, and links                | Text, images            | Background processing          | Related to reviews and community forums              | Reports section and moderated content      | Integrated into admin panel      | JSON            | HTTP POST request    | "Content moderated successfully" (Optional)    |


### 3.2 Functions  
(FR01) 1. The system shall provide the user with the ability to search for the municipality of their choice. Validation criteria: The municipality must be displayed. 

(FR02) 2. If the user enters then the list site, the system shall provide them with the ability to see a municipality list. Validation criteria: The list must be displayed after the user enters. 

(FR03) 3. If the user enters the municipality page then the system shall provide them with the ability to see detailed information about the location. Validation criteria: The information must be valid and consistent. 

(FR04) 4. The system shall provide the user with the ability to access an interactive map with routes and public transportation. Validation criteria: The user must be able to interact with the map. 

(FR05) 5. The system shall provide the user with the ability to view a calendar of events where the main festivals of the municipality can be seen. Validation criteria: The appropriate festivities must appear on the calendar. 

(FR06) 6. The system shall provide the user with the ability to leave a review of their experiences in a municipality. Validation criteria: The user must be able to submit a review. 

(FR07) 7. The system shall provide the user with the ability to rate the municipalities they have visited. Validation criteria: The user must be able to submit a rating.

(FR08) 8. The system shall provide the user with the ability to upload the photos, experiences, and travel tips available. Validation criteria: The content must be successfully uploaded. 

(FR09) 9. The system shall show the user an IA based suggestions based on user preferences and past searches; Validation criteria: The suggestions are coherent. 

(FR10) 10. The system shall allow the user to search for experiences in each municipality, including accommodation, dining, and activities.
Validation criteria: The search results must correctly display the available experiences categorized by "Where to eat," "Where to stay," and "Things to do." 

(FR11) 11. The system shall provide the user with the ability to create an account and log in to access personalized features. Validation criteria: The user must be able to register, log in, and log out. 

(FR12) 12. The system shall provide the user with the ability to register an account to access the web page. Validation criteria: The registration data must be stored correctly. 

(FR13) 13. The system should show the less searched municipalities. Validation criteria: These municipalities must be displayed on the landing page. 

(FR14) 14. The system should provide the user with the ability to apply filters to search for their preferences. Validation criteria: The filters must be adjustable, and the search results must be consistent. 

(FR15) 15. If the user enters the municipality page then the system should provide them with the ability to see a list of information and links to hotels, hostels, and rural lodgings. Validation criteria: The list must be displayed on the municipality page. 

(FR16) 16. The system should use a moderation system to prevent spam, inappropriate content, and misinformation. Validation criteria: Inappropriate content must be identified and restricted. 

(FR17) 17. The system should provide the user with the ability to suggest new destinations or update existing information. Validation criteria: User-submitted suggestions must be stored and visible upon approval. 

(FR18) 18. The system should provide the user with the ability to view toll fees along different travel routes. Validation criteria: Toll costs must be accurately displayed on relevant routes. 

(FR19) 19. The system could provide the user with the ability to save destinations for future reference. Validation criteria: Saved destinations must be accessible in the user’s profile. 

(FR20) 20. The system could provide the user with the ability to create and save personalized travel plans based on destinations, events, and accommodations. Validation criteria: Users must be able to create, edit, and access saved itineraries. 

(F221) 21. The system could provide the user with the ability to submit requests for missing features or provide feedback. Validation criteria: Submitted suggestions must be stored and accessible for review. 

(FR22) 22. The system could provide the user with the ability to switch the web application to English for international users. Validation criteria: The web application’s content must be fully translated when the language is changed. 

(FR23) 23. The system could provide a ranking badge system to reward active users based on contributions, reviews, and interactions. Validation criteria: Users must receive badges based on predefined engagement criteria. 

### 3.3 Usability Requirements  

| **ID**   | **Requirement**                                                                               | **Validation Criteria**                                                                     |
| -------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| **UR01** | The system must have a simple and intuitive design.                                         | Users should be able to navigate the web application easily without prior instructions.          |
| **UR02** | The system must use visually appealing images and a pleasant color palette.                | The web application should include high-quality images and a well-chosen color combination.      |
| **UR03** | The system must allow users to find what they need in just a few clicks.                   | Key functions (search, destinations, reviews) should be accessible within a few clicks.  |
| **UR04** | The system must provide clear and readable typography.                                      | The text should be easy to read to ensure a comfortable user experience.                 |
| **UR05** | The system must provide clear feedback when something is right or wrong.                   | Buttons, forms, and actions should provide immediate confirmation or error messages.     |

### 3.4 Performance Requirements  

| **Code**  | **Requirement**                 | **Definition**  |
|-----------|---------------------------------|----------------|
| **PR001** | **Concurrent Users Support**    | The system shall support up to **500 concurrent users** without performance degradation. This ensures a stable and responsive web application under normal and peak usage scenarios. |
| **PR002** | **Search Response Time**        | The system shall return search results for a municipality within **3 seconds** under normal load conditions. This guarantees a smooth and efficient user experience when searching for destinations. |
| **PR003** | **Data Storage Capacity**       | The web application shall handle up to **100 user reviews and 500 ratings** without impacting performance. This ensures scalability for user-generated content. |
| **PR004** | **Image Upload Performance**    | The system shall process and store images up to **5 MB** within **10 seconds** in the user-generated content section. This ensures a seamless experience when uploading travel photos. |
| **PR005** | **Route and Toll Data Loading** | The system shall load route information, including **toll costs**, within **2 seconds** after a user selects a destination. This ensures quick access to travel cost estimates. |


### 3.5 Logical Database Requirements  

| **Code**  | **Complete Requirement** | **Types of Information Used** | **Frequency of Use** | **Access Capabilities** | **Data Entities and Relationships** | **Integrity Constraints** |
|-----------|--------------------------|------------------------------|----------------------|------------------------|--------------------------------------|---------------------------|
| **LDR01** | The system must store user information, allowing authentication via email and password. | ID (Integer), Name (String), Email (String), Password (String, Hash), Profile Picture (String, URL), Preferences (JSON), Role (String) | High for reads (logins), medium for writes (registration and profile updates) | Users can manage their accounts; Admins have full access. | **Entity: `user`** | Email must be unique; password must be encrypted. |
| **LDR02** | The system must allow users to create reviews about tourist destinations. | ID (Integer), `user_id` (FK to `user`), `destination_id` (FK to `destination`), Rating (Integer, 1-5), Comment (Text), Image (String, URL), Created At (Datetime) | High for reads (viewing reviews), medium for writes (posting reviews) | Users can write and read reviews; Admins can moderate content. | **Entity: `review`** related to `user` and `destination` | Rating must be between 1 and 5; images must not exceed 5MB. |
| **LDR03** | The system must store information about tourist destinations. | ID (Integer), Name (String), Description (Text), Category (String), Location (String), Images (JSON with URLs) | High for reads (users exploring destinations), low for writes (updating information) | Users can view information; Admins can modify it. | **Entity: `destination`** | Destination name must be unique. |
| **LDR04** | The system must manage routes between destinations. | ID (Integer), Name (String), Starting Point (String), Ending Point (String), Distance (Float), Estimated Time (Float), Transport Options (JSON), Map (String, URL), `destination_id` (FK to `destination`) | High for reads (route queries), low for writes (creating/modifying routes) | Users can view routes; Admins can manage them. | **Entity: `route`** related to `destination` | Distance and estimated time cannot be negative. |
| **LDR05** | The system must store and compare travel costs. | ID (Integer), `destination_id` (FK to `destination`), Estimated Travel Cost (Float), Accommodation Cost (Float), Food Cost (Float) | High for reads (cost queries), low for writes (cost updates) | Users can view cost comparisons; Admins can modify them. | **Entity: `cost_comparison`** related to `destination` | Costs cannot be negative. |
| **LDR06** | The system must manage available accommodations at destinations. | ID (Integer), Name (String), Location (String), Price Range (String), Contact Info (String), `destination_id` (FK to `destination`) | High for reads (users looking for accommodations), medium for writes (adding/modifying accommodations) | Users can view accommodations; Admins can manage them. | **Entity: `accommodation`** related to `destination` | Contact information must be valid. |
| **LDR07** | The system must manage restaurants at destinations. | ID (Integer), Name (String), Location (String), Price Range (String), Cuisine Type (String), Contact Info (String), `destination_id` (FK to `destination`) | High for reads (users looking for restaurants), medium for writes (adding/modifying restaurants) | Users can view restaurants; Admins can manage them. | **Entity: `restaurant`** related to `destination` | Contact information must be valid. |
| **LDR08** | The system must manage events at destinations. | ID (Integer), Name (String), Date (Date), Location (String), Description (Text), Event Type (String), `destination_id` (FK to `destination`) | High for reads (users exploring events), low for writes (adding/modifying events) | Users can view events; Admins can manage them. | **Entity: `event`** related to `destination` | Event dates cannot be in the past when added. |
| **LDR09** | The system must allow users to report inappropriate content. | ID (Integer), `user_id` (FK to `user`), Report Type (String), Status (String) | Medium for reads (reviewing reports), low for writes (creating reports) | Users can report content; Admins can manage reports. | **Entity: `report`** related to `user` | Status can only be "pending," "approved," or "rejected." |


### 3.6 Design Constraints  

**Intuitive and Accessible Navigation:** 

- The web application must include a navigation menu visible on all pages.
- Users should be able to easily return to the Home page from anywhere in the application.
- Use breadcrumb navigation so users always know where they are.

**Visual Consistency and User Experience:**

- Maintain consistent colors, fonts, and button styles across all pages.
- Use a color palette appropriate for the brand or theme of the application.
- Avoid using too many different fonts—limit to a maximum of two or three throughout the system.

**Informative and Functional Home Page:**

- The home page should have a clear description of the application and its features.
- It should include quick access to the most important sections (e.g., "Explore Routes," "View Calendar," "Restaurants").

**Accessibility and Usability:**

- Ensure that text is readable (avoid very small fonts or low-contrast text).
- Use representative icons to facilitate understanding without relying solely on text.
- Include labels and placeholders in forms so users know what information to enter.

**User Feedback:**
- When a user performs an action (e.g., saving an event in the calendar), they should receive visual or audio confirmation (e.g., a message saying "Event successfully saved").
- Errors should be displayed clearly and not generically. For example:
❌ "Error: The entered date is not valid" instead of "Error 500".




---

## 4. Video  
https://youtu.be/ic9CWNK7bYA?si=K3bY2OpQa7rAPLcK
# Note:
We acknowledge that in the video, we mistakenly used the term platform instead of the correct term web application. This video was recorded on Tuesday, February 11, before we had a clear understanding of the concept. Unfortunately, we were unable to re-record it, so this note serves as a clarification to avoid any confusion.


---

## 5. Project Management  

- [Weekly 1: 2025‐01‐28](./Weekly_1)
- [Weekly 2: 2025‐01‐04](./Weekly_2)
- [Weekly 3: 2025‐02‐11](./Weekly_3)
- [Retrospective 1](./Retrospective_1) 
