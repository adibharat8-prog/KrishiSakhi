# KrishiSakhi AI - Smart Farm Assistant

KrishiSakhi AI is a data-driven expert assistant for farmers, featuring:
- **Form submission** tracking location, crop type, soil type, crop stage, and current problems (supports voice inputs!).
- **AI Expert Chatbot** using custom memory logic (with potential for Gemini API integration).
- **Farm growth history dashboards** and real-time field scans.
- **Farmer feedback log** for sharing insights.

This project is split into a **Frontend** (React app) and a **Backend** (Node.js Express app).

---

## 🛠️ Local Installation & Setup

Ensure you have [Node.js](https://nodejs.org/) installed on your machine.

### 1. Install Backend Dependencies
Navigate to the `Backend` directory and install dependencies:
```bash
cd Backend
npm install
```

### 2. Install Frontend Dependencies
Navigate to the `Frontend` directory and install dependencies:
```bash
cd Frontend
npm install
```

---

## 🚀 Running Locally (localhost)

You can run both the Backend and Frontend simultaneously.

### Step 1: Start the Backend Server
From the project root:
```bash
cd Backend
npm start
```
- The backend will start on **http://localhost:5001** (or custom PORT defined in your environment).
- **Database Fallback:** If `MONGO_URI` is not provided in your environment, the server automatically boots into **Local Mock Database Mode** (using `Backend/mock_db.json`). You do NOT need MongoDB installed locally to test the application!

### Step 2: Start the Frontend Application
From the project root:
```bash
cd Frontend
npm start
```
- The development server will launch at **http://localhost:3000** (or similar).
- The frontend will automatically detect that it is running on `localhost` and communicate directly with your local backend running on port `5001`.

---

## 📁 Project Structure

- `Backend/`: Express API server, Mongoose models, and mock database.
- `Frontend/`: React single-page application using TailwindCSS and Material UI components.
  - `src/components/`: Reusable components (e.g. `FormSection`, `MyFarm`, `KrishiChat`, `Feedback`).
