# Interview-Mate

Interview-Mate is an AI-powered interview preparation platform designed to simulate real-world interview scenarios and provide structured, actionable feedback. The application allows users to practice interviews through both text and voice interactions, helping them improve communication, technical clarity, and overall interview performance.

The project focuses on building an end-to-end system that combines frontend user experience, backend logic, authentication, and AI-driven evaluation.

---

## Project Overview

Interview-Mate enables candidates to practice interviews tailored to specific roles, experience levels, and skill sets. The platform generates interview questions dynamically and evaluates user responses across multiple dimensions, offering detailed feedback to support continuous improvement.

Key objectives of the project include:
- Simulating realistic interview environments
- Providing instant, structured performance feedback
- Demonstrating full-stack application development with AI integration

---

## Key Features

- AI-driven interview question generation based on role and skill selection
- Text and voice-based interview simulation
- Structured feedback across communication, technical understanding, and problem-solving
- Secure user authentication and session management
- Responsive and accessible user interface

---

## Technology Stack

- **Frontend**: Next.js, React, Tailwind CSS
- **Backend**: Next.js API routes (serverless architecture)
- **AI Integration**: Google Gemini, OpenAI GPT models
- **Authentication & Database**: Firebase (Client and Admin SDKs)
- **Voice & Transcription**: Vapi, Deepgram, ElevenLabs
- **Form Handling & Validation**: React Hook Form, Zod
- **UI Components**: Radix UI, shadcn/ui, Lucide Icons

---

## Getting Started

### Clone the Repository

```bash
git clone https://github.com/walterwhite777/Interview-Mate.git
cd Interview-Mate
```

---

### Install Dependencies

```bash
npm install
# or
yarn install
```

---

### Environment Setup

Create a `.env.local` file in the root directory and configure the required environment variables for Firebase, AI providers, and voice services.

```
NEXT_PUBLIC_FIREBASE_API_KEY=
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=
NEXT_PUBLIC_FIREBASE_PROJECT_ID=
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=
NEXT_PUBLIC_FIREBASE_APP_ID=
NEXT_PUBLIC_FIREBASE_MEASUREMENT_ID=

FIREBASE_PROJECT_ID=
FIREBASE_CLIENT_EMAIL=
FIREBASE_PRIVATE_KEY=

NEXT_PUBLIC_VAPI_WEB_TOKEN=
NEXT_PUBLIC_VAPI_WORKFLOW_ID=
```

---

### Run the Application

```bash
npm run dev
# or
yarn dev
```

The application will be available at:
```
http://localhost:3000
```

---

## Project Structure

```
Interview-Mate/
├── app/            # Next.js app directory (routes, layouts, APIs)
├── components/     # Reusable UI components
├── firebase/       # Firebase client and admin configuration
├── lib/            # Utility functions and server-side logic
├── constants/      # Static configuration and mappings
├── public/         # Static assets
├── types/          # TypeScript type definitions
└── README.md       # Documentation
```

---

## Use Cases

- Interview preparation for technical and non-technical roles
- Practicing communication and problem-solving skills
- AI-assisted self-evaluation and feedback
- Learning full-stack application design with AI integration

---

## Future Enhancements

- Advanced scoring and performance tracking
- Custom interview templates per company or role
- Enhanced analytics for long-term progress monitoring
- Improved personalization using user history

---

This project demonstrates hands-on experience in building a scalable, full-stack AI application by integrating frontend interfaces, backend APIs, authentication systems, and AI-powered evaluation workflows.
