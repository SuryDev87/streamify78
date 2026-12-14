# Streamify

**A real-time communication app for language-learning communities.**

Streamify brings together user onboarding, friend discovery, messaging, notifications, and video calling. The application uses Stream's chat and video services for real-time communication while managing user accounts and relationships in its own backend.

## Features

- Account registration, login, and logout.
- Profile onboarding with language and location details.
- Recommended users and friend discovery.
- Incoming and outgoing friend requests.
- Real-time chat powered by Stream Chat.
- Video calling powered by Stream Video.
- Notifications and authenticated application routes.
- Theme selection and responsive application layout.

## Architecture

```text
                    Browser
                       |
                       v
                React + Vite UI
                       |
              REST API + cookies
                       |
                       v
                Express Backend
                 /      |      \
                v       v       v
            MongoDB  JWT Auth  Stream SDK
                                |
                       +--------+--------+
                       |                 |
                       v                 v
                   Stream Chat       Stream Video
```

The backend owns account authentication, profile data, friend relationships, and the generation of Stream user tokens. The frontend uses the returned token to connect to Stream's client SDKs.

## Technology stack

| Layer | Technology |
|---|---|
| Frontend | React 19, Vite, React Router |
| Data fetching/state | TanStack Query, Zustand, Axios |
| UI | Tailwind CSS, DaisyUI, Lucide |
| Chat and video | Stream Chat, Stream Video React SDK |
| Backend | Node.js, Express |
| Database | MongoDB, Mongoose |
| Authentication | JWT, HTTP-only cookies, bcryptjs |
| Integrations | Stream Chat server SDK |

## Project structure

```text
.
├── backend/
│   └── src/
│       ├── controllers/
│       ├── lib/
│       ├── middleware/
│       ├── models/
│       ├── routes/
│       └── server.js
├── frontend/
│   └── src/
│       ├── components/
│       ├── hooks/
│       ├── lib/
│       ├── pages/
│       └── store/
└── package.json
```

## Getting started

### Prerequisites

- Node.js (LTS recommended)
- npm
- MongoDB database
- Stream account with Chat and Video credentials

### 1. Clone the repository

```bash
git clone https://github.com/SuryaDev87/streamify78.git
cd streamify78
```

### 2. Configure the backend

Create `backend/.env`:

```env
PORT=5001
MONGO_URI=your_mongodb_connection_string
JWT_SECRET_KEY=replace_with_a_long_random_secret
FRONTEND_URL=http://localhost:5173
STEAM_API_KEY=your_stream_api_key
STEAM_API_SECRET=your_stream_api_secret
```

The Stream environment variable names above match the current backend source. The `STEAM_...` spelling is present in the code; standardize it consistently in code and deployment configuration before changing the names.

### 3. Configure the frontend

Create `frontend/.env` using the existing example:

```env
VITE_STREAM_API_KEY=your_stream_api_key
```

### 4. Install dependencies

```bash
npm install
npm install --prefix backend
npm install --prefix frontend
```

### 5. Run the application

Start the backend:

```bash
cd backend
npm run dev
```

In another terminal, start the frontend:

```bash
cd frontend
npm run dev
```

Vite prints the frontend URL. Ensure `FRONTEND_URL` in the backend environment matches it.

## Important configuration and security notes

- Keep `backend/.env` and all secrets out of version control.
- Never expose the Stream API secret in frontend code. Only the public API key belongs in the browser.
- Use a long, random JWT secret and HTTPS in production.
- Restrict CORS to the intended frontend origin.
- Review authentication, authorization, input validation, and rate limiting before deploying publicly.
- The backend currently connects to MongoDB during server startup; provide a valid `MONGO_URI`.

## Screenshots

The repository currently contains no verified application screenshots to embed. Add genuine captures of the running app under `docs/screenshots/` (for example, onboarding, friends/home, chat, and video call screens), then link them here. Avoid mockups that imply functionality not present in the application.

## Roadmap

- Add automated tests for authentication and friend-request flows.
- Improve validation and API error handling.
- Add pagination for user and notification lists.
- Add stronger authorization and abuse controls.
- Capture and document the actual application screens.

## License

No license file is currently present. Contact the repository owner before reusing this code.
