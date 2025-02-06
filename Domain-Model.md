# 📌 Domain Model

![Domain Model P1](https://github.com/user-attachments/assets/2d7d5b01-ef99-45d7-82cd-8f7674d1406d)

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