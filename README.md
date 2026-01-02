📘 AI Study Quiz – React + TypeScript SPA
A modern Single Page Application (SPA) built with React, TypeScript, and Vite that allows users to:
• Paste study notes
• Generate quizzes using Google Gemini API
• Preview and save quizzes
• View quizzes in their profile
• Take quizzes interactively
• Track correct answers
This project was developed as part of the Ramverk och Komponentbaserad Utveckling examination.
---
🚀 Features
🔹 AI‑Powered Quiz Generation
Users can paste any study notes, and the app generates a structured multiple‑choice quiz using the Gemini REST API.
🔹 Interactive Quiz Taking
Users can select answers, check results, and see correct/wrong answers visually.
🔹 User Profile & Saved Quizzes
Quizzes are stored in global state (via custom useAuth hook) and displayed in the profile page.
🔹 Clean Component Architecture
Reusable components such as:
• <Card />
• <Button />
• <QuizCard />
🔹 Custom Hook
useQuizGenerator() handles:
• API calls
• Loading state
• Parsing logic
• Error handling
🔹 Routing
Built with React Router, including:
• /study
• /profile
• /quiz/:id
• /login
• /signup
🔹 TypeScript Everywhere
All components, hooks, and data structures are fully typed.

Installation & Setup.
1. Clone the repo.
2. Install dependencies(npm install)
3. Add your ".env" file (VITE_GEMINI_API_KEY=your_api_key_here )
4. Run the app(npm run dev)

Iam still building The App.
