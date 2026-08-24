# Gujarat Vidyapith Placement System

This is Phase 1 of a professional authentication system using Django and django-allauth, strictly enforcing a Google-only login flow.

## Requirements
* Python 3.10+
* SQLite (for local development)

## Installation

1. Create and activate a virtual environment:
   ```bash
   python -m venv .venv
   # Windows:
   .\.venv\Scripts\Activate
   # macOS/Linux:
   source .venv/bin/activate
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Environment Setup
1. Copy `.env.example` to `.env`:
   ```bash
   copy .env.example .env
   ```
2. Open `.env` and fill in the required variables (specifically `SECRET_KEY`, `GOOGLE_CLIENT_ID`, and `GOOGLE_CLIENT_SECRET`).

## Google OAuth Setup
To enable Google Login, you must configure a Google Cloud Project:
1. Go to the [Google Cloud Console](https://console.cloud.google.com/).
2. Create a new project or select an existing one.
3. Navigate to **APIs & Services > OAuth consent screen**.
   * Choose **External** (or Internal if using Google Workspace).
   * Fill in the App name, User support email, and Developer contact information.
   * Add scopes: `.../auth/userinfo.email` and `.../auth/userinfo.profile`.
4. Navigate to **APIs & Services > Credentials**.
   * Click **Create Credentials > OAuth client ID**.
   * Application type: **Web application**.
   * **Authorized JavaScript origins**: `http://127.0.0.1:8000` and `http://localhost:8000`
   * **Authorized redirect URIs**: `http://127.0.0.1:8000/accounts/google/login/callback/` and `http://localhost:8000/accounts/google/login/callback/`
5. Copy the generated **Client ID** and **Client Secret**.
6. Place them in your `.env` file:
   ```env
   GOOGLE_CLIENT_ID=your_client_id_here
   GOOGLE_CLIENT_SECRET=your_client_secret_here
   ```

## Database
Run the initial database migrations:
```bash
python manage.py migrate
```

## Running the Application
Start the development server:
```bash
python manage.py runserver
```

## URLs
- **Login**: `http://127.0.0.1:8000/login/`
- **Dashboard (Protected)**: `http://127.0.0.1:8000/dashboard/`
- **Google Auth Callback**: `http://127.0.0.1:8000/accounts/google/login/callback/`

## Troubleshooting
* **`redirect_uri_mismatch`**: Ensure that the exact URL (`http://127.0.0.1:8000/accounts/google/login/callback/`) is added to the Authorized Redirect URIs in your Google Cloud Console. Note that `127.0.0.1` and `localhost` are treated as different domains by Google.
* **`invalid_client`**: Double-check that your `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` in `.env` are correct and have no trailing spaces.
* **`access_denied`**: The user cancelled the Google login prompt or did not consent to the requested scopes.
* **Callback configuration problems**: Ensure `SITE_ID = 1` is in your `settings.py` and that the Site framework is properly migrating.
# Gujarat-Vidyapith-Placement-System
