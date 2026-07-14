# 🏨 OpalStay

A full-stack accommodation booking platform inspired by Airbnb, built using the MERN backend ecosystem. OpalStay allows users to discover, create, review, and manage property listings through a secure and responsive web application.

---

## 🚀 Live Demo

🔗 Add your deployed link here

Example:
https://opalstay.onrender.com

---

## 📖 Overview

OpalStay is a property rental and listing platform where users can:

* Browse accommodation listings
* View detailed property information
* Create and manage their own listings
* Upload property images
* Leave reviews and ratings
* Authenticate securely using local authentication
* Manage user-generated content with role-based authorization

The project follows the MVC (Model-View-Controller) architecture for maintainability and scalability.

---

## ✨ Features

### 👤 User Authentication

* User Signup
* User Login
* User Logout
* Password Hashing using Passport.js
* Session-based Authentication
* Flash Messages for User Feedback

### 🏠 Listing Management

* Create New Listings
* Edit Existing Listings
* Delete Listings
* View Listing Details
* Upload Property Images
* Property Location Support

### ⭐ Review System

* Add Reviews
* Delete Reviews
* Review Validation
* One-to-Many Relationship between Listings and Reviews

### 🔒 Authorization

* Only authenticated users can create listings
* Only listing owners can edit/delete their listings
* Only review authors can delete their reviews

### 🗺️ Location Features

* Property Location Storage
* Interactive Map Integration
* Geocoding Support

### 📋 Data Validation

* Server-side validation using Joi
* Custom error handling
* Prevents invalid data submission

### ☁️ Cloud Storage

* Cloudinary integration for image uploads
* Secure image management
* Optimized asset delivery

### 🏗️ Architecture

* MVC Design Pattern
* Modular Route Structure
* Middleware-Based Access Control
* Reusable Utility Functions

---

## 🛠️ Tech Stack

### Frontend

* HTML5
* CSS3
* Bootstrap 5
* JavaScript
* EJS

### Backend

* Node.js
* Express.js

### Database

* MongoDB
* Mongoose

### Authentication & Security

* Passport.js
* Passport Local Strategy
* Passport-Local-Mongoose
* Express Session
* Connect Flash

### Validation

* Joi

### File Storage

* Cloudinary
* Multer
* Multer Storage Cloudinary

### Maps & Geocoding

* Mapbox

### Development Tools

* Git
* GitHub
* VS Code

---

## 📂 Project Structure

```bash
OpalStay/
│
├── models/
│   ├── listing.js
│   ├── review.js
│   └── user.js
│
├── routes/
│   ├── listing.js
│   ├── review.js
│   └── user.js
│
├── views/
│   ├── listings/
│   ├── users/
│   ├── layouts/
│   └── includes/
│
├── public/
│   ├── css/
│   ├── js/
│   └── images/
│
├── middleware.js
├── utils/
├── cloudConfig.js
├── schema.js
├── app.js
└── package.json
```

---

## 🗄️ Database Schema

### User

```javascript
{
  username: String,
  email: String
}
```

### Listing

```javascript
{
  title: String,
  description: String,
  image: Object,
  price: Number,
  location: String,
  country: String,
  owner: ObjectId,
  reviews: [ObjectId]
}
```

### Review

```javascript
{
  rating: Number,
  comment: String,
  author: ObjectId
}
```

---

## ⚙️ Installation

### Clone Repository

```bash
git clone https://github.com/yourusername/OpalStay.git
```

```bash
cd OpalStay
```

### Install Dependencies

```bash
npm install
```

### Create Environment Variables

Create a `.env` file in the root directory:

```env
ATLASDB_URL=your_mongodb_connection_string

SECRET=your_session_secret

CLOUD_NAME=your_cloudinary_cloud_name

CLOUD_API_KEY=your_cloudinary_api_key

CLOUD_API_SECRET=your_cloudinary_api_secret

MAP_TOKEN=your_mapbox_token
```

### Run Application

```bash
node app.js
```

or

```bash
nodemon app.js
```

Visit:

```bash
http://localhost:8080
```

---

## 🔐 Security Features

* Password Hashing
* Session Authentication
* Authorization Middleware
* Route Protection
* Input Validation using Joi
* Secure Environment Variables
* Error Handling Middleware

---

## 🎯 Learning Outcomes

Through this project I gained practical experience with:

* RESTful Routing
* Authentication & Authorization
* Session Management
* MongoDB Data Modeling
* Mongoose Relationships
* MVC Architecture
* Cloudinary Integration
* Geocoding APIs
* Middleware Development
* Form Validation
* Full-Stack Application Development

---

## 📸 Screenshots

Add screenshots here:

### Home Page

![Home Page](screenshots/home.png)

### Listing Details

![Listing Details](screenshots/listing-details.png)

### Add Listing

![Add Listing](screenshots/add-listing.png)

### User Authentication

![Authentication](screenshots/auth.png)

---

## 🚀 Future Improvements

* Wishlist Feature
* Property Booking System
* Payment Gateway Integration
* User Profiles
* Search and Filter Enhancements
* Email Notifications
* Admin Dashboard
* Real-Time Messaging

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome.

1. Fork the repository
2. Create your feature branch

```bash
git checkout -b feature-name
```

3. Commit your changes

```bash
git commit -m "Added new feature"
```

4. Push to GitHub

```bash
git push origin feature-name
```

5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**Nilakshee Sahu**

* GitHub: https://github.com/yourusername
* LinkedIn: https://linkedin.com/in/yourprofile

---

### ⭐ If you found this project useful, please give it a star on GitHub!
