# Kairos-Ai
**An AI-powered productivity engine built with Next.js, Gemini, and MongoDB that deconstructs overwhelming tasks and autonomously schedules them into your Google Calendar.**
# Kairos AI ⏳
**The Autonomous Action Engine**

Kairos AI is a full-stack, AI-driven productivity application designed to cure decision paralysis and overwhelm. When presented with a massive, complex goal, Kairos autonomously deconstructs the project into discrete, actionable sub-tasks, assigns urgency tiers, calculates estimated completion times, and seamlessly schedules them directly into your Google Calendar.

## ✨ Features
* **AI Task Deconstruction:** Utilizes Google's Gemini 2.0 Flash model to logically break down vague or overwhelming prompts into step-by-step strategies.
* **Autonomous Scheduling:** Automatically calculates time blocks and pushes events directly to the user's Google Calendar.
* **Secure Cloud State:** Integrates MongoDB to securely store and manage Google OAuth 2.0 tokens.
* **Sleek "Panic Box" UI:** A minimalist, dark-mode Next.js interface designed for rapid, low-friction input.

## 🛠️ Tech Stack
* **Frontend:** Next.js (App Router), React, Tailwind CSS, TypeScript
* **Backend:** Next.js API Routes, Node.js
* **Database:** MongoDB Atlas, Mongoose
* **AI Integration:** Google Gemini API (`gemini-2.0-flash`)
* **External APIs:** Google Calendar API (`googleapis`)

## 🚀 Getting Started

### Prerequisites
To run this project locally, you will need to set up the following accounts and get their respective API keys:
1. **Google Cloud Console:** Create a project, enable the Google Calendar API, and generate OAuth 2.0 Client credentials.
2. **Google AI Studio:** Generate a free Gemini API key.
3. **MongoDB Atlas:** Set up a free M0 cluster and get your connection string.

### Installation

1. Clone the repository:
   ```bash
   git clone [https://github.com/your-username/kairos-ai.git](https://github.com/your-username/kairos-ai.git)
   cd kairos-ai

npm install

Create a .env.local file in the root directory and add your keys:

Code snippet
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
GOOGLE_REDIRECT_URI=http://localhost:3000/api/oauth2callback
GEMINI_API_KEY=your_gemini_api_key
MONGODB_URI=your_mongodb_connection_string
Start the development server:

Bash
npm run dev
Open http://localhost:3000 to view the app in your browser.
