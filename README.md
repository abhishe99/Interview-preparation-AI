# 🤖 InterviewIQ.AI

> **AI-powered mock interview platform** — Practice interviews, receive instant AI feedback, and track your interview performance.

InterviewIQ.AI is a full-stack AI-powered mock interview platform designed to help candidates prepare for technical and HR interviews. It provides personalized interview sessions, resume-based questions, AI-generated feedback, performance reports, and interview history.

---

## ✨ Features

* 🔐 **Google Authentication** — Sign in securely using your Google account
* 🤖 **AI Mock Interviews** — AI-powered interviews using OpenRouter and GPT-4o-mini
* 📄 **Resume-Based Interviews** — Upload your resume to generate personalized interview questions
* 🎭 **Multiple Interview Types** — Choose between Technical, HR, and Mixed interviews
* 📊 **AI Performance Reports** — Receive detailed feedback and performance analysis after every interview
* 📜 **Interview History** — Track and review previous interview sessions
* 💳 **Credits & Payments** — Purchase interview credits using Razorpay
* ⏱️ **Live Interview Timer** — Complete interviews within a defined time limit
* 📈 **Personalized Preparation** — Identify strengths and areas for improvement based on previous interview performance

---

## 🛠️ Tech Stack

| Layer              | Technology                                 |
| ------------------ | ------------------------------------------ |
| **Frontend**       | React 19, Vite, TailwindCSS, Redux Toolkit |
| **Backend**        | Node.js, Express.js                        |
| **Database**       | MongoDB Atlas, Mongoose                    |
| **AI**             | OpenRouter API, GPT-4o-mini                |
| **Authentication** | Firebase Authentication, Google Sign-In    |
| **Payments**       | Razorpay                                   |

---

## 🏗️ Application Architecture

```text
                         ┌───────────────────┐
                         │       User        │
                         └─────────┬─────────┘
                                   │
                                   ▼
                         ┌───────────────────┐
                         │  React Frontend   │
                         │ React + Vite +    │
                         │ TailwindCSS       │
                         └─────────┬─────────┘
                                   │
                              REST API
                                   │
                                   ▼
                         ┌───────────────────┐
                         │  Express Backend  │
                         │      Node.js      │
                         └───────┬───┬───────┘
                                 │   │
                   ┌─────────────┘   └─────────────┐
                   ▼                               ▼
          ┌──────────────────┐             ┌──────────────────┐
          │   MongoDB Atlas  │             │  OpenRouter API  │
          │                  │             │   GPT-4o-mini    │
          │ User & Interview │             │                  │
          │      Data        │             │   AI Services    │
          └──────────────────┘             └──────────────────┘
                                 │
                                 ▼
                         ┌──────────────────┐
                         │     Razorpay     │
                         │     Payments     │
                         └──────────────────┘
```

---

## 🚀 Getting Started

### Prerequisites

Make sure the following are available on your system:

* Node.js v18 or higher
* MongoDB Atlas account
* Firebase project with Google Authentication enabled
* OpenRouter API access
* Razorpay account

---

## 📥 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/Arvind-Singh00/InterviewIQ.AI.git
cd InterviewIQ.AI
```

---

### 2. Setup the Backend

Navigate to the server directory:

```bash
cd server
npm install
```

Create a `.env` file inside the `server` directory:

```env
PORT=8000
MONGODB_URL=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
OPENROUTER_API_KEY=your_openrouter_api_key
RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_key_secret
CORS_ORIGIN=http://localhost:5173
```

Start the development server:

```bash
npm run dev
```

The backend will be available at:

```text
http://localhost:8000
```

---

### 3. Setup the Frontend

Open another terminal and navigate to the client directory:

```bash
cd client
npm install
```

Create a `.env` file inside the `client` directory:

```env
VITE_SERVER_URL=http://localhost:8000
VITE_FIREBASE_APIKEY=your_firebase_api_key
VITE_RAZORPAY_KEY_ID=your_razorpay_key_id
```

Start the frontend:

```bash
npm run dev
```

The frontend will be available at:

```text
http://localhost:5173
```

---

## 🔥 Firebase Authentication Setup

InterviewIQ.AI uses Firebase Authentication with Google Sign-In.

### Setup Steps

1. Create a project in Firebase.
2. Open **Authentication** in the Firebase Console.
3. Enable the **Google** sign-in provider.
4. Register the web application.
5. Configure the Firebase credentials in the frontend environment file.

```env
VITE_FIREBASE_APIKEY=your_firebase_api_key
```

---

## 🤖 OpenRouter AI Integration

InterviewIQ.AI uses the OpenRouter API to power its AI interview functionality.

The AI system is responsible for:

* Generating interview questions
* Creating resume-based questions
* Evaluating candidate responses
* Generating interview feedback
* Producing detailed performance reports

The OpenRouter configuration is provided through:

```env
OPENROUTER_API_KEY=your_openrouter_api_key
```

---

## 💳 Razorpay Integration

Razorpay is integrated into the platform to manage the interview credit system.

The payment system allows users to purchase credits that can be used to conduct AI-powered mock interviews.

Backend configuration:

```env
RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_key_secret
```

Frontend configuration:

```env
VITE_RAZORPAY_KEY_ID=your_razorpay_key_id
```

---

## 📁 Project Structure

```text
InterviewIQ.AI/
│
├── client/
│   ├── public/
│   │
│   └── src/
│       ├── components/       # Reusable UI components
│       ├── pages/            # Application pages
│       ├── redux/            # Redux Toolkit state management
│       └── utils/            # Firebase and utility configuration
│
├── server/
│   ├── controllers/          # Request and business logic
│   ├── models/               # Mongoose database schemas
│   ├── routes/               # API routes
│   ├── services/             # OpenRouter and Razorpay services
│   ├── middlewares/          # Authentication and file upload middleware
│   └── config/               # Database and application configuration
│
└── README.md
```

---

## 🔌 API Endpoints

### Authentication

| Method | Endpoint           | Description                      |
| ------ | ------------------ | -------------------------------- |
| `POST` | `/api/auth/google` | Sign in or register using Google |
| `GET`  | `/api/auth/logout` | Log out the current user         |

### User

| Method | Endpoint                 | Description                               |
| ------ | ------------------------ | ----------------------------------------- |
| `GET`  | `/api/user/current-user` | Retrieve the currently authenticated user |

### Interview

| Method | Endpoint                 | Description                           |
| ------ | ------------------------ | ------------------------------------- |
| `POST` | `/api/interview/create`  | Create a new interview session        |
| `GET`  | `/api/interview/history` | Retrieve the user's interview history |

### Payments

| Method | Endpoint                    | Description                     |
| ------ | --------------------------- | ------------------------------- |
| `POST` | `/api/payment/create-order` | Create a Razorpay payment order |

---

## 🔄 Application Workflow

```text
                         User
                          │
                          ▼
                Google Authentication
                          │
                          ▼
                      Dashboard
                          │
              ┌───────────┴───────────┐
              │                       │
              ▼                       ▼
        Upload Resume          Select Interview Type
              │                       │
              └───────────┬───────────┘
                          │
                          ▼
                Start Mock Interview
                          │
                          ▼
                 AI Question Generation
                          │
                          ▼
                  Live Interview Session
                          │
                          ▼
                 AI Response Evaluation
                          │
                          ▼
                Performance Report
                          │
                          ▼
                  Interview History
```

---

## 🎯 Future Improvements

* 🗣️ Voice-based AI interviews
* 🎥 Video interview mode
* 🧠 Adaptive interview difficulty
* 📈 Advanced performance analytics
* 📚 Topic-wise interview preparation
* 🏆 Interview preparation leaderboard
* 📊 Detailed candidate performance dashboard
* 💬 Real-time AI interview conversations

---

## 👨‍💻 Author

**Abhishek Tomar**

InterviewIQ.AI is a full-stack AI-powered interview preparation platform built using modern web technologies, cloud services, and generative AI.

---

## ⭐ Support

If you find **InterviewIQ.AI** useful, consider giving the repository a ⭐ on GitHub.





