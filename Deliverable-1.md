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
The purpose of the "Antioquia Off the Map" project is to address the lack of visibility and promotion for municipalities in Antioquia that have significant tourism potential but remain overshadowed by more popular destinations like Medellín, Guatapé, and Jardín. This issue often results in unequal tourism distribution, limited economic growth for local communities, and missed opportunities for travelers to explore authentic cultural and natural experiences. "Antioquia Off the Map" was conceived to offer a solution by providing a centralized platform that highlights these lesser-known towns, offering detailed information on routes, accommodations, restaurants, and events. The project aims to promote equitable tourism development, support local economies, and inspire travelers to discover the hidden gems of Antioquia.

### 1.2 Scope  
We will develop a web application named "Antioquia Off the Map", a platform to promote tourism in lesser-known municipalities of Antioquia. The software will include:
- Municipalities List: Categorized destinations for easy browsing.
- Detailed Municipality Pages: Comprehensive info on attractions, accommodations, and local traditions.
- Interactive Maps: Detailed routes and transport options.
- Events Calendar: Local festivals and events.
- User Reviews & Ratings: Community-driven reviews for destinations and services.
The platform aims to promote equitable tourism, support local economies, and inspire travelers to explore hidden gems in Antioquia. 

### 1.3 Product Overview  
#### 1.3.1 Product Perspective  
"Antioquia Off the Map" is a web application designed to centralize information about tourist destinations in Antioquia, focusing on lesser-known municipalities. As a standalone product, it operates independently, relying on modern web browsers for optimal performance and responsive design to ensure accessibility on both desktop and mobile devices.

Developed using the Django web framework with Python, the application integrates frontend and backend functionalities seamlessly. It utilizes a relational database (PostgreSQL or MySQL) for efficient data management and incorporates external APIs for interactive maps and geolocation services.

The core functionality of "Antioquia Off the Map" revolves around providing personalized travel recommendations, user-generated content, and real-time information on routes, accommodations, and local events.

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
Performance may be affected by users' hardware capabilities, particularly in rural areas with limited connectivity. Older devices or low-spec smartphones may struggle with demanding features, such as interactive maps or high-resolution images, leading to slower performance.

c. Integration with External Platforms:
The app's integration with external services, such as mapping systems or social networks, could be limited by their respective API constraints. For instance, services like Google Maps may impose usage quotas, which could restrict the number of location requests. Social media platforms may also limit data sharing and access, which could affect the integration of user-generated content.

d. Parallel Operation:
During high-traffic periods, such as the Flower Festival or the Christmas season, simultaneous user access may challenge the app's scalability. This could lead to slower response times or potential outages if the system is overloaded.

e. Audit Functions:
Effective auditing may be limited by data availability and the system's ability to track user behavior. To address issues like spam or false information, the platform could implement a user reporting systems, enabling the detection of inappropriate content.

f. Control Functions:
Real-time updates, such as route availability and event schedules, require timely synchronization with external data sources. Delays in updating this information could lead to inaccuracies, impacting user experience and decision-making.

g. Signal Handshake Protocols:
Signal protocols like XON-XOFF or ACK-NACK may be impacted by network congestion or synchronization problems. In areas with weak mobile coverage or public Wi-Fi network issues, communication delays or data loss could disrupt app performance.

h. Quality Requirements
The platform must be reliable, scalable, and high-performing, necessitating regular testing and optimization. Given the interactive nature of the platform, quality control is crucial to moderate user-generated content. This ensures that information remains accurate and relevant, preventing misunderstandings and maintaining trust.

i. Criticality of the Application
The app's success depends on providing accurate and fast tourist information while safeguarding user data.

j. Safety and Security Considerations
Basic security measures, such as encryption and secure authentication, must be implemented to protect user data. While the platform doesn’t handle highly sensitive data, the registration system will collect personal information, and it is critical to ensure the privacy and security of that data.

k.Physical/Mental Considerations
While not a fully inclusive platform, the app should prioritize user-friendly design to ensure intuitive navigation. Basic accessibility features will help users easily find relevant information and enjoy a seamless experience.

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
| **SEO**                   | Search Engine Optimization. Techniques to improve the platform’s visibility and ranking on search engines like Google. |
| **UI/UX**                 | User Interface/User Experience. Refers to the design, layout, and usability of the platform, ensuring a smooth and intuitive experience for users. |
| **User-Generated Content**| Content (e.g., photos, reviews, tips) created and shared by users on the platform, enhancing community engagement and trust. |
| **XON-XOFF**              | A flow control protocol used in data communication to manage the transmission of data between devices, preventing data overflow. |
| **Tourism in Antioquia**  | Refers to the activities, services, and infrastructure related to travel and exploration in the department of Antioquia, Colombia, including cultural, natural, and gastronomic attractions. |

---

## 2. References  

The following sources provide supporting data and insights for the development of "Antioquia Off the Map":

- Secretaría de Turismo Antioquia. (n.d.). Intelligence Tourism System of Antioquia (SITA). Retrieved from [Secretaría de Turismo Antioquia](https://secretaria.turismoantioquia.travel/wp-content/uploads/2023/12/1.Preferencias-de-viaje-de-los-turistas-en-Antioquia-1.pdf).

This source provides insights into the current tourism infrastructure and data management systems in Antioquia.

- Antioquia Es Mágica. (2023). Well-being - Antioquia es Mágica. Retrieved from [Turismo Antioquia](https://turismoantioquia.travel/).

A similar platform to our project but with a different focus, offering inspiration for design and functionality.

- Viajes Comfama. (2021). Tourism and Ecotourism in Antioquia | Destinations in Antioquia. Retrieved from [Viajes Comfama](https://www.viajescomfama.com/destinos/antioquia).

This source highlights popular and lesser-known destinations in Antioquia, providing valuable data for our platform.

- Tripadvisor. (n.d.). Tourism Attractions in Antioquia. Retrieved from [Tripadvisor](https://www.tripadvisor.co/Attractions-g2437756-Activities-Antioquia_Department.html).

A well-known platform for tourism reviews and recommendations, offering insights into user preferences and expectations.

- User Survey Data. (2025). Independent Survey on Travel Preferences in Antioquia. Conducted via Google Forms.
This survey gathered insights from potential users regarding their travel preferences and challenges when exploring lesser-known destinations in Antioquia. The data played a key role in defining the software requirements. [Survey Link](https://docs.google.com/forms/d/e/1FAIpQLSeG-otfH4Xg_EMV24lSOTRDYiXLcRzfgicI89iL1_br1GX8Kw/viewform?usp=sharing).  
 
---

## 3. Specific Requirements  
# External Interfaces - Antioquia Off The Map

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
| **Favorites and Wishlist Interface**        | Allows users to save destinations for future reference       | User input; stored in database                             | List of destinations selected by the user       | Text, images            | Real-time                      | Related to detailed information and itinerary generation | Favorites section in user profile         | Personal profile page            | JSON, SQL       | HTTP POST request    | "Destination saved to favorites" (Optional)    |

This document describes the main external interfaces that will enable user interaction with the platform, ensuring accuracy and accessibility of the presented information.



### 3.2 Functions  
*(Add your content here...)*  

### 3.3 Usability Requirements  
*(Add your content here...)*  

### 3.4 Performance Requirements  
*(Add your content here...)*  

### 3.5 Logical Database Requirements  
*(Add your content here...)*  

### 3.6 Design Constraints  
*(Add your content here...)*  

---

## 4. Video  
*(Add your content here...)*  

---

## 5. Project Management  
*(Add your content here...)*  
