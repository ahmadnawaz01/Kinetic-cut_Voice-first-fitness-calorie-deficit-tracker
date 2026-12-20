# Kinetic Cut — AI-Powered Fitness & Calorie Deficit Tracker

<p align="center">
  <strong>Track smarter. Eat better. Move stronger.</strong>
</p>

<p align="center">
  A voice-first, AI-powered fitness and nutrition tracking platform built with React, FastAPI, MongoDB Atlas, and Google Gemini.
</p>

---

## Overview

**Kinetic Cut** is a full-stack AI-powered fitness and calorie-deficit tracking application designed to simplify personal fitness management through voice and text interactions.

Users can create personalized fitness goals, track meals, record physical activities, monitor daily calorie consumption, and visualize their progress through an interactive dashboard.

The application combines a modern React Progressive Web App (PWA) with a FastAPI backend, MongoDB Atlas database, and Google Gemini AI services.

Its intelligent logging system allows users to describe meals and workouts naturally using voice or text. Gemini processes these descriptions and extracts structured nutritional and activity information.

Kinetic Cut also uses a deterministic mathematical engine to calculate Basal Metabolic Rate (BMR), Total Daily Energy Expenditure (TDEE), calorie deficits, and estimated weight-loss timelines.

### Key Highlights

- AI-powered voice and text food recognition.
- Intelligent workout and activity tracking.
- Personalized calorie-deficit calculations.
- Real-time fitness dashboard.
- Combined meal and activity smart logging.
- Secure JWT authentication.
- Offline draft support.
- Installable Progressive Web Application.
- MongoDB Atlas cloud database integration.

---

## Features

### 1. Authentication & Account Management

- User registration and login.
- JWT-based authentication.
- Access-token refresh mechanism.
- Secure password hashing using bcrypt.
- HTTP-only refresh-token cookies.
- Session restoration.
- User-specific data isolation.

### 2. Personalized Fitness Goals

Users can create and manage personalized fitness goals using:

- Gender and age.
- Height and current weight.
- Target weight.
- Current and target body-fat percentage.
- Activity level.
- Automatic or manual maintenance calories.
- Custom daily calorie targets.
- Weight-loss pace.
- Goal start date.

The backend calculates:

- Basal Metabolic Rate (BMR).
- Total Daily Energy Expenditure (TDEE).
- Daily calorie target.
- Required cumulative calorie deficit.
- Estimated days to reach the target.

### 3. AI-Powered Meal Logging

Users can describe their meals through voice or text.

Example:

"I ate two boiled eggs, two slices of bread, and a glass of milk."

The AI extracts:

- Food names.
- Food quantities.
- Calories.
- Protein.
- Carbohydrates.
- Fats.

The separate meal-logging workflow provides an editable preview before saving.

### 4. AI-Powered Activity Tracking

Users can describe physical activities naturally.

Example:

"I walked for 45 minutes and completed 5,000 steps, then did 30 minutes of weightlifting."

The AI extracts:

- Activity name.
- Duration.
- Steps.
- Exercise intensity.
- Estimated calories burned.

Users can review and confirm activity information before saving.

### 5. Unified Smart Logging

Kinetic Cut also provides a combined smart logger.

Users can describe food consumption and physical activity in a single message.

Example:

"I ate 200 grams of grilled chicken and went for a 45-minute walk."

The backend automatically:

1. Processes the user's message.
2. Identifies meals and activities.
3. Extracts nutritional information.
4. Estimates calories burned.
5. Calculates updated daily totals.
6. Saves detected entries.
7. Recalculates the daily calorie deficit.

Unlike the separate logging workflow, smart logging saves detected entries immediately without an editable preview.

### 6. Interactive Fitness Dashboard

The dashboard provides:

- Total calorie deficit required.
- Cumulative calorie deficit.
- Remaining deficit.
- Daily calorie deficit or surplus.
- Total calories consumed.
- Calories burned through activities.
- Protein consumption.
- Carbohydrate consumption.
- Fat consumption.
- Daily meals and activity entries.
- Logging streak.
- Historical progress.

### 7. History & Progress Tracking

- Paginated daily logging history.
- Historical meal and activity records.
- Date-based dashboard navigation.
- Daily calorie tracking.
- Previous fitness progress.

### 8. Offline PWA Support

- Installable on supported mobile and desktop devices.
- Cached application assets.
- IndexedDB-based offline drafts.
- Offline text and voice capture.
- Pending meal/activity preview processing after reconnecting.

Final AI processing, authentication, dashboard requests, and database saves require backend connectivity. Smart drafts require explicit submission after reconnecting.

---

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React 18, JavaScript |
| Routing | React Router |
| Styling | Tailwind CSS, Custom CSS |
| Icons | Lucide React |
| Frontend Build | Vite |
| Progressive Web App | Vite PWA, Workbox |
| Backend | Python, FastAPI |
| API Server | Uvicorn |
| Validation | Pydantic V2 |
| Database | MongoDB Atlas |
| Database Driver | Motor |
| Authentication | JWT, Python-JOSE, Passlib, bcrypt |
| AI Integration | Google Gemini API |
| Speech-to-Text | Gemini Transcription |
| AI Processing | Gemini Structured Outputs |
| Rate Limiting | SlowAPI |
| Offline Storage | IndexedDB |
| Testing | Pytest, Pytest-Asyncio, HTTPX, Playwright |

---

## System Architecture

Kinetic Cut follows a client-server architecture.

The React frontend communicates with the FastAPI backend through REST APIs. The backend handles authentication, fitness calculations, AI processing, and database operations.

### High-Level Architecture

```mermaid
flowchart TD
    U[User]
    PWA[React Progressive Web App]
    API[FastAPI REST API]
    AUTH[Authentication & Security]
    MATH[Deterministic Math Engine]
    AI[Gemini AI Service]
    STT[Gemini Speech-to-Text]
    NLP[AI Food & Activity Parsing]
    DB[(MongoDB Atlas)]

    U --> PWA
    PWA --> API
    API --> AUTH
    API --> MATH
    API --> AI
    AI --> STT
    AI --> NLP
    AUTH --> DB
    MATH --> DB
    NLP --> DB
    API --> PWA
    PWA --> U
```

### AI Request Flow

```mermaid
flowchart TD
    A[User Voice or Text Input]
    B[React Frontend]
    C[FastAPI Backend]
    D{Input Type}
    E[Gemini Transcription]
    F[Gemini Structured Parsing]
    G[Extract Meals and Activities]
    H[Calculate Nutritional and Activity Totals]
    I[Save to MongoDB]
    J[Return Structured Response]
    K[Update Dashboard]

    A --> B
    B --> C
    C --> D
    D -->|Voice| E
    D -->|Text| F
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
    J --> B
    B --> K
```

---

## Repository Structure

The repository contains both the frontend and backend applications.

```text
kinetic-cut/
│
├── frontend/
│   │
│   ├── public/
│   │   ├── fonts/
│   │   ├── athlete.jpg
│   │   ├── icon-192.png
│   │   ├── icon-512.png
│   │   └── apple-touch-icon.png
│   │
│   ├── src/
│   │   ├── main.jsx
│   │   ├── api.js
│   │   ├── queue.js
│   │   ├── metrics.js
│   │   ├── style.css
│   │   └── fonts.css
│   │
│   ├── tests/
│   │   ├── metrics.test.js
│   │   └── smoke.cjs
│   │
│   ├── .env.example
│   ├── index.html
│   ├── vite.config.js
│   ├── tailwind.config.js
│   ├── postcss.config.js
│   ├── vercel.json
│   ├── package.json
│   └── package-lock.json
│
├── backend/
│   │
│   ├── app/
│   │   ├── main.py
│   │   │
│   │   ├── core/
│   │   │   ├── config.py
│   │   │   ├── exceptions.py
│   │   │   ├── limiter.py
│   │   │   └── security.py
│   │   │
│   │   ├── db/
│   │   │   └── mongodb.py
│   │   │
│   │   ├── schemas/
│   │   │   ├── auth.py
│   │   │   ├── goal.py
│   │   │   └── log.py
│   │   │
│   │   ├── services/
│   │   │   ├── math_engine.py
│   │   │   └── gemini_service.py
│   │   │
│   │   └── routers/
│   │       ├── health.py
│   │       ├── auth.py
│   │       ├── goals.py
│   │       ├── logs.py
│   │       └── dashboard.py
│   │
│   ├── tests/
│   │   ├── test_math_engine.py
│   │   └── test_api.py
│   │
│   ├── requirements.txt
│   ├── .env.example
│   └── README.md
│
└── README.md
```

---

## Getting Started

### Prerequisites

Install the following before running the project:

- Node.js 20 or later.
- npm.
- Python 3.11 or later.
- MongoDB Atlas account.
- Google Gemini API key.
- Git.

### 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
cd kinetic-cut
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create a Python virtual environment:

```powershell
python -m venv .venv
```

Activate the environment:

```powershell
.\.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create the environment configuration:

```powershell
Copy-Item .env.example .env
```

Configure the environment variables inside `.env`.

Start the FastAPI server:

```bash
uvicorn app.main:app --reload
```

The backend will normally run at:

```text
http://127.0.0.1:8000
```

API documentation:

- Swagger UI: http://127.0.0.1:8000/docs
- ReDoc: http://127.0.0.1:8000/redoc
- OpenAPI JSON: http://127.0.0.1:8000/openapi.json

Health endpoint:

```text
GET /api/v1/health
```

### 3. Frontend Setup

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Create the environment file:

```powershell
Copy-Item .env.example .env
```

Configure the API URL:

```env
VITE_API_BASE_URL=http://127.0.0.1:8000/api/v1
```

Start the development server:

```bash
npm run dev
```

The frontend will normally run at:

```text
http://localhost:5173
```

### 4. Run the Complete Application

Start both applications in separate terminals.

| Application | URL |
|---|---|
| React Frontend | http://localhost:5173 |
| FastAPI Backend | http://127.0.0.1:8000 |
| Swagger Documentation | http://127.0.0.1:8000/docs |

---

## Environment Variables

### Backend Configuration

Create `backend/.env`:

```env
# MongoDB Atlas
MONGODB_URI=mongodb+srv://<username>:<password>@<cluster>.mongodb.net/?retryWrites=true&w=majority
MONGODB_DB_NAME=kinetic_cut

# Authentication
JWT_SECRET_KEY=replace_with_a_strong_random_secret_key
JWT_ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
REFRESH_TOKEN_EXPIRE_DAYS=7

# Google Gemini AI
GEMINI_API_KEY=your_gemini_api_key_here
GEMINI_TRANSCRIBE_MODEL=gemini-transcribe-1
GEMINI_MODEL=gemini-3.5-flash-lite

# Application Configuration
ENVIRONMENT=development
ALLOWED_ORIGINS=http://localhost:5173
```

### Frontend Configuration

Create `frontend/.env`:

```env
VITE_API_BASE_URL=http://127.0.0.1:8000/api/v1
```

**Important:** Never commit `.env` files or expose MongoDB credentials, JWT secrets, or Gemini API keys in the frontend.

---

## Backend Architecture

### 1. Authentication Layer

The backend implements secure authentication using:

- JWT access tokens.
- HTTP-only refresh-token cookies.
- Password hashing with bcrypt.
- Token expiration and refresh.
- Protected API endpoints.
- User ownership validation.

Protected requests require:

```http
Authorization: Bearer <access_token>
```

### 2. MongoDB Database

The backend uses MongoDB Atlas with the asynchronous Motor driver.

Main collections:

| Collection | Purpose |
|---|---|
| `users` | User accounts and authentication information |
| `goals` | Personal fitness goals and calculated targets |
| `daily_logs` | Daily meal and activity records |

Indexes are created automatically when the backend starts.

### 3. Deterministic Mathematical Engine

Implemented in:

```text
backend/app/services/math_engine.py
```

The mathematical engine handles fitness calculations without delegating numerical calculations to the AI model.

#### BMR Calculation

Mifflin-St Jeor equation:

Male:

```text
BMR = (10 × weight) + (6.25 × height) - (5 × age) + 5
```

Female:

```text
BMR = (10 × weight) + (6.25 × height) - (5 × age) - 161
```

#### TDEE Calculation

```text
TDEE = BMR × Activity Multiplier
```

Activity multipliers:

| Activity Level | Multiplier |
|---|---:|
| Sedentary | 1.2 |
| Light | 1.375 |
| Moderate | 1.55 |
| Active | 1.725 |
| Very Active | 1.9 |

#### Total Required Calorie Deficit

```text
Total Deficit = Weight Loss (kg) × 7700
```

#### Daily Deficit

```text
Daily Deficit =
(TDEE + Activity Calories Burned) - Calories Consumed
```

A positive value represents a calorie deficit, while a negative value represents a calorie surplus.

#### Estimated Weight-Loss Timeline

```text
Estimated Days =
Total Required Deficit / Daily Deficit Target
```

The backend rounds the estimated timeline up to a whole number of days.

---

## Gemini AI Integration

Implemented in:

```text
backend/app/services/gemini_service.py
```

Kinetic Cut integrates Google Gemini for natural-language understanding and audio transcription.

### AI Services

| Model | Responsibility |
|---|---|
| `gemini-transcribe-1` | Voice-to-text transcription |
| `gemini-3.5-flash-lite` | Meal parsing, activity parsing, and AI goal summaries |

### AI Processing Capabilities

- Audio transcription.
- Food identification.
- Food quantity extraction.
- Nutritional information extraction.
- Physical activity identification.
- Workout duration extraction.
- Activity calorie estimation.
- Structured JSON responses.
- AI-generated goal summaries.

Pydantic Structured Outputs are used to validate structured AI responses.

The mathematical engine remains responsible for authoritative fitness calculations.

---

## API Documentation

All backend API endpoints use the following base URL:

```text
/api/v1
```

### Authentication Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/auth/register` | Register a new user |
| POST | `/auth/login` | Authenticate a user |
| POST | `/auth/refresh` | Refresh access token |
| POST | `/auth/logout` | Log out |
| GET | `/auth/me` | Get authenticated user |

### Goal Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/goals` | Create or replace an active goal |
| GET | `/goals/active` | Retrieve the active goal |

### Meal Logging Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/logs/parse-text` | Parse meal text |
| POST | `/logs/parse-voice` | Transcribe and parse meal audio |
| POST | `/logs/confirm` | Save a reviewed meal |
| DELETE | `/logs/{log_date}/entries/{entry_id}` | Delete a meal entry |

### Activity Logging Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/logs/activity/parse-text` | Parse activity text |
| POST | `/logs/activity/parse-voice` | Parse activity audio |
| POST | `/logs/activity/confirm` | Save reviewed activity |
| DELETE | `/logs/{log_date}/activities/{activity_id}` | Delete activity |

### Smart Logging Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/logs/smart/text` | Automatically parse and save meals and activities |
| POST | `/logs/smart/voice` | Transcribe, parse, and save meals and activities |

### Dashboard & History Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/dashboard?date=YYYY-MM-DD` | Retrieve dashboard information |
| GET | `/logs/history?page=1&limit=20` | Retrieve paginated history |
| GET | `/logs/{log_date}` | Retrieve daily logs |

### Health Endpoint

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Check backend and database connectivity |

For complete request and response schemas, refer to the interactive Swagger documentation.

---

## Testing

### Backend Testing

Navigate to the backend directory:

```bash
cd backend
```

Run the automated test suite:

```bash
pytest -v
```

Tests include:

- Fitness mathematical calculations.
- Authentication lifecycle.
- Goal creation.
- Meal logging.
- Activity logging.
- Dashboard functionality.
- User data ownership and access protection.
- Rate-limit behavior.

### Frontend Testing

Navigate to the frontend directory:

```bash
cd frontend
```

Run unit tests:

```bash
npm test
```

Install the Playwright Chromium browser:

```bash
npx playwright install chromium
```

Build the frontend:

```bash
npm run build
```

Start the production preview:

```bash
npm run preview
```

Run browser smoke tests in another terminal:

```bash
npm run test:smoke
```

The browser smoke tests use mocked backend responses and should be complemented with real backend integration and device testing.

---

## Deployment

### Frontend Deployment

The frontend can be deployed using platforms such as Vercel.

1. Configure `VITE_API_BASE_URL`.
2. Install dependencies using `npm ci` or `npm install`.
3. Build the application using `npm run build`.
4. Deploy the generated `dist/` directory.
5. Configure SPA routing to redirect application routes to `index.html`.
6. Enable HTTPS.

### Backend Deployment

The FastAPI backend can be deployed to a Python-compatible hosting platform.

1. Configure MongoDB Atlas.
2. Configure the Gemini API key.
3. Set a strong JWT secret.
4. Configure production CORS origins.
5. Set `ENVIRONMENT=production`.
6. Install dependencies.
7. Start the application using Uvicorn.
8. Verify the `/api/v1/health` endpoint.

### Production Security

- Use HTTPS for frontend and backend.
- Restrict CORS to trusted frontend domains.
- Protect environment variables.
- Use strong JWT signing secrets.
- Configure secure refresh-token cookies.
- Keep dependencies updated.
- Never expose database credentials in client-side code.

---

## Known Limitations

- AI-generated nutrition and activity values are estimates and may not reflect exact real-world values.
- AI processing requires internet connectivity.
- The separate meal and activity logging workflow requires user confirmation before saving.
- Smart logging saves immediately and does not provide an editable preview.
- Offline drafts are stored locally and are not guaranteed to synchronize in the background.
- Browser cookie restrictions can affect authentication refresh across different domains.
- Frontend automated smoke tests use mocked backend responses.
- Actual AI processing depends on Google Gemini API availability and rate limits.

---

## Future Improvements

Potential future development directions include:

- Advanced fitness analytics and visual progress charts.
- Personalized AI fitness recommendations.
- More detailed nutrition analysis.
- Weekly and monthly progress reports.
- Advanced workout planning.
- Improved offline synchronization.
- Additional wearable-device integrations.
- AI-generated meal and workout suggestions.
- More comprehensive integration and end-to-end testing.

---

## Author

**Ahmad Nawaz**

Full-Stack Developer | AI & Generative AI Enthusiast

---

## Project Vision

Kinetic Cut aims to make fitness tracking simpler, smarter, and more accessible by combining artificial intelligence with reliable mathematical calculations.

Instead of manually entering every meal and workout, users can simply describe their daily activities using natural language.

The goal is to create an intelligent fitness companion that helps users understand their nutrition, monitor their physical activity, and make more informed decisions about their fitness journey.

**Track smarter. Eat better. Move stronger.**

---

<p align="center">
  <strong>Built with React, FastAPI, MongoDB Atlas & Google Gemini AI.</strong>
</p>
