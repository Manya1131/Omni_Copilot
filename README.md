# Omni Copilot

AI-powered productivity assistant connecting Google Calendar, Drive, Gmail, and Notion through a unified chat interface.

---

## 🐛 Bug Fix: Google OAuth 307 Redirect Loop

### Root Cause
The callback route was calling `flow.fetch_token(code=code)`.

When only `code=` is passed, `oauthlib` internally reconstructs the redirect URL as just the bare `redirect_uri` (no `state` or other params). It then compares this stripped URL against the full OAuth response — the mismatch raises a `MismatchingStateError`, which FastAPI converts into a **307 Temporary Redirect** back to the same callback URL, creating a redirect loop.

### Fix Applied
Two files were changed:

**`backend/app/integrations/google_auth.py`**
- Sets `OAUTHLIB_INSECURE_TRANSPORT=1` at the top of the file (before imports)
- `handle_google_callback()` now accepts `request_url` (the full callback URL)
- Uses `flow.fetch_token(authorization_response=full_url)` — gives oauthlib the complete URL with all params, eliminating the mismatch

**`backend/app/routes/auth.py`**
- Injects FastAPI's `Request` object into the callback handler
- Passes `str(request.url)` to `handle_google_callback()`
- Changes redirects from default `307` to explicit `302` so browsers always re-issue a GET

---

## 🚀 Setup & Running

### Prerequisites
- Python 3.11+
- Node.js 18+
- MongoDB (local or Atlas)

### Backend

```bash
cd backend

# Create and activate virtual environment
python -m venv venv
source venv/bin/activate       # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Configure environment (edit .env with your values)
# Required: GOOGLE_CLIENT_ID, GOOGLE_CLIENT_SECRET, GROQ_API_KEY, MONGODB_URI, ENCRYPTION_KEY, SECRET_KEY

# Run
uvicorn app.main:app --reload --port 8000
```

### Frontend

```bash
cd frontend
npm install
npm run dev
# Opens at http://localhost:3000
```

### Google OAuth Setup
1. Go to [Google Cloud Console](https://console.cloud.google.com/) → APIs & Services → Credentials
2. Create or edit your OAuth 2.0 Client ID
3. Add `http://localhost:8000/api/auth/google/callback` to **Authorized redirect URIs**
4. Copy Client ID and Secret to `backend/.env`

---

## 📁 Project Structure

```
omni-copilot/
├── backend/
│   ├── app/
│   │   ├── config/         # Settings, database connection
│   │   ├── integrations/   # Google OAuth flow  ← FIXED
│   │   ├── models/         # Pydantic schemas
│   │   ├── routes/         # API endpoints      ← FIXED
│   │   ├── services/       # AI & chat logic
│   │   ├── tools/          # Calendar, Drive, Gmail, Notion tools
│   │   └── utils/          # Encryption, file parsing
│   ├── .env
│   └── requirements.txt
└── frontend/
    ├── src/
    │   ├── app/            # Next.js pages
    │   ├── components/     # Chat, Sidebar UI
    │   ├── hooks/          # useUser, useChat
    │   └── lib/            # API client
    └── package.json
```
