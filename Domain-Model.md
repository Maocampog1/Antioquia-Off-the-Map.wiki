# 📌 Domain Model

![Domain Model P1](https://github.com/user-attachments/assets/aa1fda1e-0317-4fc9-aca1-097092aa5c48)

## Entities 

- Users
- Reports
- Reviews
- Itineraries
- Destinations
- Routes
- Cost Comparison
- Accommodations
- Events


## 📜 Business Rules
These are the rules that define how the system works. Each entity has constraints that need to be respected.

### 🚀 User Rules
- A user must be registered to leave reviews, create itineraries, and report content.
- Users can only edit and delete their own reviews.
- A user can report inappropriate content (spam, offensive language).
- Users cannot review the same destination more than once.

### 🌍 Destination Rules
- A destination must have at least one category (Ecotourism, Cultural, Gastronomic, etc.).
- Each destination must be unique (no duplicates).
- A destination can only be reviewed by registered users.

### 🛤️ Route Rules
- Each route must belong to at least one destination.
- A route must have a transport option (car, bus, walking, etc.).

### 📆 Event Rules
- Events must be linked to a destination.
- Past events cannot be modified.
- Events must have a valid date (future or present).

### 🏨 Accommodation Rules
- Accommodations must be associated with a destination.
- An accommodation must have a price range.

### ⭐ Review Rules
- Reviews must include a rating (1-5).
- Users cannot delete reviews after 24 hours.
- Reviews cannot contain offensive language (moderated).
- Reviews must be linked to a valid destination, route, or accommodation.

### 🗺️ Itinerary Rules
- Users can only create personal itineraries (cannot edit others').
- Itineraries must contain at least one destination.

### 💰 Cost Comparison Rules
- Cost estimates must be updated regularly.
- Users can view costs but cannot modify them.

### 🛑 Moderation Rules
- Reports must be reviewed within 48 hours.
- A user can report a review only once.
- Reports must include a reason.