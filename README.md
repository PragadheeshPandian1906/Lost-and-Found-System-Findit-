

---

# 🔎 FindIT — AI Powered Lost & Found System

> An intelligent Lost & Found platform that leverages **AI-driven similarity matching, image analysis, and real-time notifications** to reconnect people with their lost belongings.

---

## 🚀 Overview

FindIT is a full-stack AI-powered Lost & Found system designed to:

* Allow users to report **lost and found items**
* Perform **text + image similarity matching**
* Generate intelligent keyword extraction using AI
* Notify users automatically when a potential match is found
* Provide chat-based communication between matched users
* Support location-based reporting using maps

This system combines **Machine Learning, Cloud Storage, and Scalable Backend Architecture** into one seamless workflow.

---

## 🧠 Core Features

### 🔹 Authentication & User Management

* Firebase Authentication (Secure JWT verification)
* Role-based user profiles
* Protected API routes

### 🔹 Lost & Found Item Reporting

* Upload item details (title, description, category, location)
* Optional image upload
* Cloudinary integration for image storage

### 🔹 AI-Based Matching

* Gemini AI → Structured keyword extraction
* Python AI Server → Similarity scoring
* Hybrid matching:

  * Text similarity
  * Image similarity
  * Keyword overlap scoring
* Match threshold filtering

### 🔹 Smart Notifications

* Automatic notification when match score exceeds threshold
* Read/unread status tracking
* Real-time match visibility

### 🔹 Chat System

* Direct chat between matched users
* Secure conversation access

### 🔹 Location-Based Reporting

* Map integration for reporting item location
* Geo-context for better match precision

---

## 🏗️ System Architecture

```
User (Frontend)
      │
      ▼
Node.js + Express Backend
      │
      ├── Firebase Auth (JWT Verification)
      ├── Firestore (Data Storage)
      ├── Cloudinary (Image Upload)
      ├── Gemini AI (Keyword Extraction)
      └── Python AI Server (/match endpoint)
                 │
                 ▼
         Similarity Scoring Engine
                 │
                 ▼
            Match + Notification
```

---

## 🛠️ Tech Stack

### Backend

* Node.js
* Express.js
* Firebase Admin SDK
* Firestore
* Multer (memory storage)
* Cloudinary

### AI Layer

* Gemini AI (Structured keyword extraction)
* Python AI Server (Similarity scoring)
* NLP-based matching logic

### Frontend

* ReactJS (Card-based dashboard UI)
* Role-based views
* Real-time notifications

### Deployment

* Backend: Render / Railway / VPS
* AI Server: Python microservice deployment
* Image Hosting: Cloudinary
* Auth & DB: Firebase

---

## 🔄 Complete Workflow

1. User logs in using Firebase Authentication.
2. User reports lost or found item.
3. Image (if provided) → Uploaded to Cloudinary.
4. Description → Sent to Gemini AI for structured keywords.
5. Data stored in Firestore.
6. Backend calls Python AI server:

   * Computes similarity with existing opposite-type items.
   * Generates match scores.
7. If score ≥ threshold:

   * Match stored.
   * Notification generated.
8. Users can chat and coordinate recovery.

---

## 📂 API Endpoints

### 👤 Users

* `POST /api/users/register`
* `GET /api/users/profile`

### 🔴 Lost Items

* `POST /api/lost-items`
* `GET /api/lost-items`
* `GET /api/lost-items/:id`
* `DELETE /api/lost-items/:id`

### 🟢 Found Items

* `POST /api/found-items`
* `GET /api/found-items`
* `GET /api/found-items/:id`
* `DELETE /api/found-items/:id`

### 🤝 Matches

* `GET /api/matches/:itemType/:itemId`

### 🔔 Notifications

* `GET /api/notifications`
* `PATCH /api/notifications/:id/read`

### ⚙️ System

* `GET /health`
* `GET /test/python-ai`

---

## 🔒 Security Considerations

* Firebase JWT verification middleware
* Role-based access control
* Secure Cloudinary uploads (memory buffer)
* Input validation & sanitization
* Protected match retrieval
* AI server endpoint isolation

---

## 📊 AI Matching Strategy

Similarity score is computed using:

```
FinalScore =
  α(Text Similarity)
+ β(Keyword Overlap)
+ γ(Image Similarity)
```

Where weights are tuned for optimal match precision.

---

## 📈 Scalability & Performance

* Microservice architecture (Node + Python AI)
* Stateless backend
* Firestore scalable document model
* Cloud-based image hosting
* Match threshold optimization to reduce false positives

---

## 🎯 Real-World Impact

* Reduces manual searching effort
* Increases recovery rate using AI
* Provides structured and intelligent item classification
* Scalable for campuses, public transport, malls, smart cities

---

## 🧪 Future Enhancements

* Advanced image embedding models (CLIP / ViT)
* Real-time WebSocket notifications
* Fraud detection module
* Admin analytics dashboard
* Geo-fencing-based match prioritization

---

## 👨‍💻 Author

**Pragadheesh Pandian**

AI Enthusiast | Full-Stack Developer | ML Engineer
Passionate about building intelligent, scalable, and socially impactful systems.

---

## ⭐ If you like this project

Give it a ⭐ on GitHub and feel free to contribute!

---

