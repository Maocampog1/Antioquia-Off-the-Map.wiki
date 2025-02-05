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
<html>
<body>
<!--StartFragment--><h3 style="font-weight: var(--ds-font-weight-strong); font-size: calc(var(--ds-md-zoom)*16px); line-height: 1.5; margin: calc(var(--ds-md-zoom)*16px)0 calc(var(--ds-md-zoom)*12px)0; color: rgb(64, 64, 64); font-family: Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Noto Sans&quot;, Ubuntu, Cantarell, &quot;Helvetica Neue&quot;, Oxygen, &quot;Open Sans&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong>1.4 Definitions</strong></h3><p style="margin: calc(var(--ds-md-zoom)*12px)0; font-size: 16.002px; line-height: var(--ds-md-line-height); color: rgb(64, 64, 64); font-family: Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Noto Sans&quot;, Ubuntu, Cantarell, &quot;Helvetica Neue&quot;, Oxygen, &quot;Open Sans&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Below is a list of technical terms and acronyms used in this document, along with their definitions:</p>
Term | Definition
-- | --
API | Application Programming Interface. A set of protocols for integrating software applications.
Backend | The server-side part of the application that handles data processing and storage.
Frontend | The client-side part of the application that users interact with directly.
GPS | Global Positioning System. A technology used for geolocation and mapping.
Municipality | A local administrative division in Antioquia, Colombia, with unique cultural and natural attractions.
SEO | Search Engine Optimization. Techniques to improve the platform’s visibility on search engines.
User-Generated Content | Content (e.g., photos, reviews, tips) created and shared by users on the platform.
UI/UX | User Interface/User Experience. Refers to the design and usability of the platform.

<hr style="height: 1px; margin: calc(var(--ds-md-zoom)*12px)0; background: rgb(var(--ds-rgb-label-3)); border: none; display: block; color: rgb(64, 64, 64); font-family: Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Noto Sans&quot;, Ubuntu, Cantarell, &quot;Helvetica Neue&quot;, Oxygen, &quot;Open Sans&quot;, sans-serif; font-size: 16.002px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><h3 style="font-weight: var(--ds-font-weight-strong); font-size: calc(var(--ds-md-zoom)*16px); line-height: 1.5; margin: calc(var(--ds-md-zoom)*16px)0 calc(var(--ds-md-zoom)*12px)0; color: rgb(64, 64, 64); font-family: Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Noto Sans&quot;, Ubuntu, Cantarell, &quot;Helvetica Neue&quot;, Oxygen, &quot;Open Sans&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong>2. References</strong></h3><p style="margin: calc(var(--ds-md-zoom)*12px)0; font-size: 16.002px; line-height: var(--ds-md-line-height); color: rgb(64, 64, 64); font-family: Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Noto Sans&quot;, Ubuntu, Cantarell, &quot;Helvetica Neue&quot;, Oxygen, &quot;Open Sans&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">The following sources provide supporting data and insights for the development of<span> </span><strong>"Antioquia Off the Map"</strong>:</p><ol start="1" style="margin: calc(var(--ds-md-zoom)*12px)0; padding-left: calc(var(--ds-md-zoom)*24px); color: rgb(64, 64, 64); font-family: Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Noto Sans&quot;, Ubuntu, Cantarell, &quot;Helvetica Neue&quot;, Oxygen, &quot;Open Sans&quot;, sans-serif; font-size: 16.002px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><li><p style="margin: 0px 0px 4px; font-size: var(--ds-md-font-size); line-height: var(--ds-md-line-height);"><strong>Secretaría de Turismo Antioquia</strong>. (n.d.).<span> </span><em>Intelligence Tourism System of Antioquia (SITA)</em>. Retrieved from<span> </span><a href="https://www.turismoantioquia.com/" target="_blank" rel="noreferrer" style="color: rgb(var(--ds-rgb-link)); transition: box-shadow var(--ds-transition-duration)var(--ds-ease-in-out); border-radius: calc(var(--ds-md-zoom)*6px); border-left: 3px solid rgba(var(--ds-rgba-transparent)); border-right: 3px solid rgba(var(--ds-rgba-transparent)); border-top: 2px solid rgba(var(--ds-rgba-transparent)); border-bottom: 2px solid rgba(var(--ds-rgba-transparent)); margin-left: -3px; margin-right: -3px; text-decoration: none; position: relative;">Secretaría de Turismo Antioquia</a>.</p><ul style="margin-top: 4px; margin-right: ; margin-bottom: 0px; margin-left: ; padding-left: calc(var(--ds-md-zoom)*24px);"><li><p style="margin-top: 0px; margin-right: 0px; margin-bottom: 0px !important; margin-left: 0px; font-size: var(--ds-md-font-size); line-height: var(--ds-md-line-height);">This source provides insights into the current tourism infrastructure and data management systems in Antioquia.</p></li></ul></li><li style="margin-top: 4px;"><p style="margin: 0px 0px 4px; font-size: var(--ds-md-font-size); line-height: var(--ds-md-line-height);"><strong>Antioquia Es Mágica</strong>. (2023).<span> </span><em>Well-being - Antioquia es Mágica</em>. Retrieved from<span> </span><a href="https://www.antioquiaesmagica.com/" target="_blank" rel="noreferrer" style="color: rgb(var(--ds-rgb-link)); transition: box-shadow var(--ds-transition-duration)var(--ds-ease-in-out); border-radius: calc(var(--ds-md-zoom)*6px); border-left: 3px solid rgba(var(--ds-rgba-transparent)); border-right: 3px solid rgba(var(--ds-rgba-transparent)); border-top: 2px solid rgba(var(--ds-rgba-transparent)); border-bottom: 2px solid rgba(var(--ds-rgba-transparent)); margin-left: -3px; margin-right: -3px; text-decoration: none; position: relative;">Turismo Antioquia</a>.</p><ul style="margin-top: 4px; margin-right: ; margin-bottom: 0px; margin-left: ; padding-left: calc(var(--ds-md-zoom)*24px);"><li><p style="margin-top: 0px; margin-right: 0px; margin-bottom: 0px !important; margin-left: 0px; font-size: var(--ds-md-font-size); line-height: var(--ds-md-line-height);">A similar platform to our project but with a different focus, offering inspiration for design and functionality.</p></li></ul></li><li style="margin-top: 4px;"><p style="margin: 0px 0px 4px; font-size: var(--ds-md-font-size); line-height: var(--ds-md-line-height);"><strong>Viajes Comfama</strong>. (2021).<span> </span><em>Tourism and Ecotourism in Antioquia | Destinations in Antioquia</em>. Retrieved from<span> </span><a href="https://www.viajescomfama.com/" target="_blank" rel="noreferrer" style="color: rgb(var(--ds-rgb-link)); transition: box-shadow var(--ds-transition-duration)var(--ds-ease-in-out); border-radius: calc(var(--ds-md-zoom)*6px); border-left: 3px solid rgba(var(--ds-rgba-transparent)); border-right: 3px solid rgba(var(--ds-rgba-transparent)); border-top: 2px solid rgba(var(--ds-rgba-transparent)); border-bottom: 2px solid rgba(var(--ds-rgba-transparent)); margin-left: -3px; margin-right: -3px; text-decoration: none; position: relative;">Viajes Comfama</a>.</p><ul style="margin-top: 4px; margin-right: ; margin-bottom: 0px; margin-left: ; padding-left: calc(var(--ds-md-zoom)*24px);"><li><p style="margin-top: 0px; margin-right: 0px; margin-bottom: 0px !important; margin-left: 0px; font-size: var(--ds-md-font-size); line-height: var(--ds-md-line-height);">This source highlights popular and lesser-known destinations in Antioquia, providing valuable data for our platform.</p></li></ul></li><li style="margin-top: 4px;"><p style="margin: 0px 0px 4px; font-size: var(--ds-md-font-size); line-height: var(--ds-md-line-height);"><strong>Tripadvisor</strong>. (n.d.).<span> </span><em>Tourism Attractions in Antioquia</em>. Retrieved from<span> </span><a href="https://www.tripadvisor.com/" target="_blank" rel="noreferrer" style="color: rgb(var(--ds-rgb-link)); transition: box-shadow var(--ds-transition-duration)var(--ds-ease-in-out); border-radius: calc(var(--ds-md-zoom)*6px); border-left: 3px solid rgba(var(--ds-rgba-transparent)); border-right: 3px solid rgba(var(--ds-rgba-transparent)); border-top: 2px solid rgba(var(--ds-rgba-transparent)); border-bottom: 2px solid rgba(var(--ds-rgba-transparent)); margin-left: -3px; margin-right: -3px; text-decoration: none; position: relative;">Tripadvisor</a>.</p><ul style="margin-top: 4px; margin-right: ; margin-bottom: 0px; margin-left: ; padding-left: calc(var(--ds-md-zoom)*24px);"><li><p style="margin-top: 0px; margin-right: 0px; margin-bottom: 0px !important; margin-left: 0px; font-size: var(--ds-md-font-size); line-height: var(--ds-md-line-height);">A well-known platform for tourism reviews and recommendations, offering insights into user preferences and expectations.</p></li></ul></li><li style="margin-top: 4px;"><p style="margin: 0px 0px 4px; font-size: var(--ds-md-font-size); line-height: var(--ds-md-line-height);"><strong>User Survey Data</strong>. (2023).<span> </span><em>Independent Survey on Travel Preferences in Antioquia</em>. Conducted via Google Forms.</p><ul style="margin-top: 4px; margin-right: ; margin-bottom: 0px; margin-left: ; padding-left: calc(var(--ds-md-zoom)*24px);"><li><p style="margin-top: 0px; margin-right: 0px; margin-bottom: 0px !important; margin-left: 0px; font-size: var(--ds-md-font-size); line-height: var(--ds-md-line-height);">This survey gathered insights from potential users regarding their travel preferences and challenges when exploring lesser-known destinations in Antioquia. The data played a key role in defining the software requirements.<span> </span><a href="https://forms.google.com/" target="_blank" rel="noreferrer" style="color: rgb(var(--ds-rgb-link)); transition: box-shadow var(--ds-transition-duration)var(--ds-ease-in-out); border-radius: calc(var(--ds-md-zoom)*6px); border-left: 3px solid rgba(var(--ds-rgba-transparent)); border-right: 3px solid rgba(var(--ds-rgba-transparent)); border-top: 2px solid rgba(var(--ds-rgba-transparent)); border-bottom: 2px solid rgba(var(--ds-rgba-transparent)); margin-left: -3px; margin-right: -3px; text-decoration: none; position: relative;">Survey Link</a>.</p></li></ul></li></ol><!--EndFragment-->
</body>
</html>1.4 Definitions
Below is a list of technical terms and acronyms used in this document, along with their definitions:

Term	Definition
API	Application Programming Interface. A set of protocols for integrating software applications.
Backend	The server-side part of the application that handles data processing and storage.
Frontend	The client-side part of the application that users interact with directly.
GPS	Global Positioning System. A technology used for geolocation and mapping.
Municipality	A local administrative division in Antioquia, Colombia, with unique cultural and natural attractions.
SEO	Search Engine Optimization. Techniques to improve the platform’s visibility on search engines.
User-Generated Content	Content (e.g., photos, reviews, tips) created and shared by users on the platform.
UI/UX	User Interface/User Experience. Refers to the design and usability of the platform.

---

## 2. References  

The following sources provide supporting data and insights for the development of "Antioquia Off the Map":

Secretaría de Turismo Antioquia. (n.d.). Intelligence Tourism System of Antioquia (SITA). Retrieved from [Secretaría de Turismo Antioquia](https://www.turismoantioquia.com/).

This source provides insights into the current tourism infrastructure and data management systems in Antioquia.

Antioquia Es Mágica. (2023). Well-being - Antioquia es Mágica. Retrieved from [Turismo Antioquia](https://www.antioquiaesmagica.com/).

A similar platform to our project but with a different focus, offering inspiration for design and functionality.

Viajes Comfama. (2021). Tourism and Ecotourism in Antioquia | Destinations in Antioquia. Retrieved from [Viajes Comfama](https://www.viajescomfama.com/).

This source highlights popular and lesser-known destinations in Antioquia, providing valuable data for our platform.

Tripadvisor. (n.d.). Tourism Attractions in Antioquia. Retrieved from [Tripadvisor](https://www.tripadvisor.com/).

A well-known platform for tourism reviews and recommendations, offering insights into user preferences and expectations.

User Survey Data. (2023). Independent Survey on Travel Preferences in Antioquia. Conducted via Google Forms.

This survey gathered insights from potential users regarding their travel preferences and challenges when exploring lesser-known destinations in Antioquia. The data played a key role in defining the software requirements. [Survey Link](https://forms.google.com/).  
 

---

## 3. Specific Requirements  
### 3.1 External Interfaces  
*(Add your content here...)*  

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
