# AI Resume Analyzer

An AI-powered web application that helps users analyze their resumes, evaluate ATS compatibility, receive personalized improvement suggestions, and prepare for interviews using Google's Gemini AI.

## Overview

AI Resume Analyzer is a web application built using Node.js, Express.js, EJS, and MongoDB. It allows users to upload their resumes and receive AI-generated feedback to understand their strengths, identify missing skills, and improve their resumes for job applications.

The application also provides interview preparation functionality to help users prepare for technical interviews.

## Features

- **Resume Upload:** Upload PDF resumes for analysis.
- **AI-Powered Analysis:** Generate resume feedback using Google's Gemini AI.
- **ATS Compatibility:** Evaluate resume compatibility and identify areas for improvement.
- **Improvement Suggestions:** Receive recommendations to improve resume content and presentation.
- **User Authentication:** User registration and login functionality.
- **Session Management:** Maintain authenticated user sessions.
- **Analysis History:** Store resume analysis reports using MongoDB.
- **Interview Preparation:** Access interview questions and preparation features.

## Technology Stack

| Category        | Technologies                 |
| --------------- | ---------------------------- |
| Backend         | Node.js, Express.js          |
| Frontend        | EJS, HTML5, CSS3, JavaScript |
| Database        | MongoDB Atlas, Mongoose      |
| AI Integration  | Google Gemini API            |
| Authentication  | Express Session, bcryptjs    |
| File Upload     | Multer                       |
| PDF Processing  | pdf-parse                    |
| Session Storage | connect-mongodb-session      |
| Version Control | Git, GitHub                  |

## Project Structure

```text
Ai-Resume-Analyzer/
│
├── controllers/
│   ├── authc.js
│   ├── error.js
│   └── userc.js
│
├── models/
│   ├── analysis.js
│   └── login.js
│
├── routers/
│   ├── auth.js
│   └── user.js
│
├── public/
│   └── CSS files
│
├── views/
│   ├── auth/
│   ├── error/
│   └── font/
│
├── uploads/
│
├── app.js
├── package.json
├── package-lock.json
├── nodemon.json
├── .env.example
├── .gitignore
└── README.md
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/debmalyaparya88/Ai-Resume-Analyzer.git
```

### 2. Navigate to the Project Directory

```bash
cd Ai-Resume-Analyzer
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the root directory.

```env
PORT=3002
MONGODB_URI=your_mongodb_connection_string
SESSION_SECRET=your_session_secret
GEMINI_API_KEY=your_gemini_api_key
```

Replace the placeholder values with your own credentials.

**Important:** Never upload your `.env` file, API keys, database credentials, or private resume files to GitHub.

### 5. Configure MongoDB

This project uses MongoDB for storing user information, resume analysis reports, and session data.

You can configure a MongoDB Atlas database by:

1. Creating a MongoDB Atlas account.
2. Creating and configuring a database cluster.
3. Creating a database user.
4. Allowing your IP address through Network Access.
5. Adding the MongoDB connection string to your `.env` file.

Ensure that your database connection and session-store configuration use valid MongoDB credentials.

### 6. Start the Application

```bash
npm start
```

### 7. Open in Browser

```text
http://localhost:3002
```

## Application Workflow

1. Register or log in to your account.
2. Upload your resume in PDF format.
3. The application processes the uploaded resume.
4. Resume information is analyzed using the Gemini AI integration.
5. The application presents analysis results and improvement suggestions.
6. Users can access the available interview preparation features.

## Security Considerations

- Passwords are hashed using bcryptjs.
- Authentication is managed using Express Session.
- Session data is stored using MongoDB session storage.
- Environment variables are used to protect sensitive credentials.
- Uploaded resumes and
