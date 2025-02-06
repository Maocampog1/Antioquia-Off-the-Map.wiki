# 📌 Domain Model

![Domain Model P1](https://github.com/user-attachments/assets/ddb143f6-36d6-4124-8c72-cca1c5d7b4a6)

## 🧩 Entities 

- Users
- Reports
- Reviews
- Destinations
- Routes
- Cost Comparison
- Accommodations
- Events
- Restaurants

## 🔄 Relationships

- User-Reports: A user can report innapropiate content.
- User-Reviews: A user can create multiple reviews.

- Reviews-Destination: A review belongs to a destination, route, restaurant or accommodation. ???

- Destination-Routes: A destination can have multiple routes. 
- Destination-CostComparison: A destination has a cost estimatiion.
- Destination-Restaurants: A destination can have multiple routes
- Destinations-Accommodation: A destination can have multiple routes
- Destionation-Events: A destination can have multiple routes

## 📜 Business Rules

### 🚀 User Rules
- A user must be registered to leave reviews, create itineraries, and report content.
- Users can only edit and delete their own reviews.
- A user can report inappropriate content (spam, offensive language).

### 🌍 Destination Rules
- A destination must have at least one category (Ecotourism, Cultural, Gastronomic, etc.).
- Each destination must be unique (no duplicates).
- A destination can only be reviewed by registered users.

### 🛤️ Route Rules
- A route must have a transport option (car, bus, walking, etc.).

### 📆 Event Rules
- Events must be linked to a destination.
- Events must have a valid date (future or present).

### 🏨 Accommodation Rules
- Accommodations must be associated with a destination.
- An accommodation must have a price range.

### 🍔 Restaurants Rules
- A restaurant must be associated with a destination.

### ⭐ Review Rules
- Reviews must include a rating (1-5).
- Reviews cannot contain offensive language (moderated).
- Reviews must be linked to a valid destination, route, or accommodation.

### 💰 Cost Comparison Rules
- Users can view costs but cannot modify them.

### 🛑 Reports Rules
- A user can report a review only once.
- Reports must include a reason.