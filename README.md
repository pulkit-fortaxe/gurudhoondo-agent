# Gurudhoondo Agent

## 📄 Brief: Understanding Gurudhoondo

### 1. 🧠 Overview

**Gurudhoondo** is a **student–tutor aggregation platform** that enables **any individual (guru)** to teach **any skill** through **live 1-on-1 online sessions**.

Unlike traditional platforms, Gurudhoondo is:

* **Not course-based (like Udemy)**
* **Not limited to academics**
* **Focused on personalized, real-time learning**

---

### 2. 🎯 Core Vision

To create a platform where:

> “Anyone who knows something can teach it, and anyone who wants to learn can find the right guru instantly.”

---

### 3. 🧩 Key Differentiation

| Platform | Model | Limitation |
| --------------- | -------------------- | ----------------------- |
| Udemy | Recorded courses | No personalization |
| YouTube | Free content | No structure |
| UrbanPro | Tutor listing | Limited flexibility |
| **Gurudhoondo** | Live 1-on-1 sessions | Personalized + flexible |

**Unique Value:**

* Live learning
* Personalized sessions
* Flexible topics (beyond academics)
* Marketplace-driven discovery

---

### 4. 👥 User Types

#### A. Learners (Students)

* Search for skills/topics
* Book 1-on-1 sessions
* Choose guru based on profile, ratings, pricing

#### B. Gurus (Tutors)

* Create profile
* List skills/services
* Set pricing per session
* Manage schedule
* Conduct sessions

---

### 5. 🏷️ Initial Categories (High-Level)

Platform should launch with ~10 categories:

1. Academics (Math, Science, etc.)
2. Fitness & Yoga
3. Music & Dance
4. Language Learning
5. Coding & Tech
6. Career & Interview Prep
7. Business & Finance
8. Creative Skills (Design, Editing)
9. Spirituality & Meditation
10. Hobbies (Chess, Cooking, etc.)

Each category should support **subcategories and tags**.

---

### 6. 🔑 Core Features

#### 🧑‍🏫 Guru Side

* Profile creation (bio, skills, experience)
* Session pricing (per hour/session)
* Availability calendar
* Dashboard (earnings, bookings)
* Ratings & reviews

#### 🎓 Student Side

* Search & filters (category, price, rating)
* Guru profile view
* Booking system
* Payment system
* Session history

#### ⚙️ Platform Core

* Real-time session booking
* Video integration (Zoom/WebRTC)
* Payment gateway integration
* Review system
* Notifications (email/WhatsApp)

---

### 7. 💰 Revenue Model

* Commission per session (10–30%)
* Premium guru listings (boost visibility)
* Subscription plans (future)
* Featured placements

---

### 8. 🔄 User Flow

**Student Flow:**

1. Search skill
2. Browse gurus
3. View profile
4. Book session
5. Pay
6. Attend session
7. Leave review

**Guru Flow:**

1. Sign up
2. Create profile
3. Set pricing & availability
4. Get bookings
5. Conduct session
6. Earn money

---

### 9. 🧠 Smart Features (Future Scope)

* AI-based guru recommendations
* Skill demand analytics
* Dynamic pricing suggestions
* AI session summaries
* AI matching (student ↔ guru)

---

### 10. 🏗️ Suggested Tech Architecture

#### Frontend

* React / Next.js

#### Backend

* Node.js / Django

#### Database

* PostgreSQL / MongoDB

#### Integrations

* Video: Zoom API / WebRTC
* Payments: Stripe / Razorpay
* Notifications: Twilio / WhatsApp API

---

### 11. 📊 Scalability Considerations

* Multi-category expansion
* Global payments & currencies
* Time zone handling
* High concurrency for sessions
* Rating/reputation system integrity

---

### 12. 🚀 MVP Scope (Phase 1)

Focus only on:

* Guru onboarding
* Student search
* Booking + payment
* Basic video integration
* Reviews

Avoid:

* AI features (initially)
* Complex subscriptions

---

### 13. 🎯 Goal for OpenClaw

Build a system that:

* Is **modular and scalable**
* Can support **marketplace dynamics**
* Allows **rapid feature addition (AI, subscriptions, etc.)**
* Optimizes for **conversion (search → booking → payment)**
