# 🏥✨ AI Health Assistant

### 🚀 Smart Healthcare | AI Powered | Full Stack App

![AI Health Assistant](https://img.shields.io/badge/AI-Health%20Assistant-blueviolet?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Active-success?style=for-the-badge)
![Made With](https://img.shields.io/badge/Made%20With-%E2%9D%A4%EF%B8%8F-red?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)
![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-brightgreen?style=for-the-badge)

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Installation & Setup](#-installation--setup)
- [Usage](#-usage)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🌟 Overview

AI Health Assistant is an **intelligent healthcare platform** that helps users:

- 🧠 Analyze symptoms using AI
- 📄 Understand medical reports instantly
- 🎤 Interact using voice
- 📊 Track health trends
- 🌍 Access multi-language support

---

## 🔥 Features

### 🤖 AI Powered Diagnosis
- Smart symptom → disease prediction
- Safe medical suggestions
- Real-time chatbot

### 📄 Report Analyzer
- Upload medical reports (PDF)
- AI summarizes complex data
- Easy-to-understand explanations

### 🎤 Voice Input
- Speak instead of typing
- Fast and user-friendly

### 📊 Dashboard
- Health analytics graphs
- Activity tracking
- History insights

### ⚠️ Risk Score Indicator
- Calculates health risk %
- Helps users take early action

### 🌍 Multi-Language Support
- English 🇺🇸
- Hindi 🇮🇳
- (Extendable to more languages)

---

## 🛠️ Tech Stack

### 💻 Frontend
- React.js ⚛️
- Tailwind CSS 🎨
- Chart.js 📊

### 🔧 Backend
- Node.js 🚀
- Express.js
- MongoDB 🍃

### 🤖 AI & APIs
- OpenAI API
- Google Maps API
- Speech Recognition API

---

## 📁 Project Structure

```
AI-Health-Assistant/
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   └── chat.js         # Chat UI component
│   │   ├── componenets/
│   │   │   └── Dashboard.js    # Dashboard component
│   │   ├── App.js              # Main React app
│   │   ├── api.js              # API calls
│   │   └── i18n.js             # Multi-language support
│   └── Package.json
├── backend/
│   ├── middleware/
│   │   └── auth.js             # Authentication middleware
│   ├── models/
│   │   ├── user.js             # User schema
│   │   └── chat.js             # Chat schema
│   ├── routes/
│   │   ├── aiRoutes.js         # AI-related routes
│   │   ├── authRoutes.js       # Auth routes
│   │   └── reportRoutes.js     # Report upload routes
│   ├── server.js               # Express server entry point
│   └── Package.json
├── backend.env                 # Environment variables (do not commit)
└── README.md
```

---

## ⚙️ Installation & Setup

### Prerequisites

Make sure you have the following installed:
- [Node.js](https://nodejs.org/) (v16 or higher)
- [npm](https://www.npmjs.com/) or [yarn](https://yarnpkg.com/)
- [MongoDB](https://www.mongodb.com/) (local or Atlas)
- An [OpenAI API Key](https://platform.openai.com/)

---

### 1. Clone the Repository

```bash
git clone https://github.com/rajsatyamraj03-collab/AI-Health-Assistant..git
cd AI-Health-Assistant.
```

---

### 2. Backend Setup

```bash
# Navigate to backend (files are in root for now)
# Install backend dependencies
npm install
```

Create a `.env` file in the root (use `backend.env` as reference):

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
OPENAI_API_KEY=your_openai_api_key
JWT_SECRET=your_jwt_secret
```

Start the backend server:

```bash
node "backend server.js"
```

---

### 3. Frontend Setup

```bash
cd frontend
npm install
npm start
```

The app will run at `http://localhost:3000`

---

## 🚀 Usage

1. **Register / Login** — Create an account or log in
2. **Describe Symptoms** — Type or speak your symptoms to the AI chatbot
3. **Upload Reports** — Upload a PDF medical report for AI analysis
4. **View Dashboard** — Check your health history, risk score, and trends
5. **Switch Language** — Use the language toggle for Hindi/English support

---

## 🤝 Contributing

Contributions are welcome! Follow these steps:

1. **Fork** the repository
2. **Create a branch:**
```bash
git checkout -b feature/your-feature-name
```
3. **Make your changes** and test them
4. **Commit:**
```bash
git commit -m "feat: describe your change"
```
5. **Push:**
```bash
git push origin feature/your-feature-name
```
6. **Open a Pull Request** on GitHub

### Commit Message Format
- `feat:` — new feature
- `fix:` — bug fix
- `docs:` — documentation changes
- `style:` — formatting changes
- `refactor:` — code refactoring

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

## 🙌 Acknowledgements

- [OpenAI](https://openai.com/) for the AI API
- [MongoDB Atlas](https://www.mongodb.com/atlas) for cloud database
- [React.js](https://reactjs.org/) for the frontend framework
- All contributors of this project 💙

---

> ⚠️ **Disclaimer:** This tool is for informational purposes only and does not replace professional medical advice.
