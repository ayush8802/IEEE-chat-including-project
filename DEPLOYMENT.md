# Deploying IEEE Matchmaking on Railway

This guide outlines how to deploy the IEEE Matchmaking application (Backend + Frontend) on Railway.

## Prerequisites

- A [Railway](https://railway.app/) account.
- The [GitHub CLI](https://cli.github.com/) (optional, but recommended for pushing code) or Git installed.
- Your Supabase project credentials (`SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`).

## Step 1: Deploying the Backend

1.  **Create a New Project on Railway**:
    - Go to your specific project or create a new one.
    - Click "New Service" -> "GitHub Repo".
    - Select this repository (`ieee-match-making`).

2.  **Configure the Backend Service**:
    - Click on the newly created service card.
    - Go to **Settings**.
    - Scroll down to the **Build** section.
    - Set the **Root Directory** to `/backend`.
    - Railway should automatically detect `package.json` and the start command (`npm start`).

3.  **Set Environment Variables**:
    - Go to the **Variables** tab.
    - Add the following variables (copy values from your local `.env` or Supabase dashboard):
        - `SUPABASE_URL`
        - `SUPABASE_ANON_KEY`
        - `SUPABASE_SERVICE_ROLE_KEY`
        - `NODE_ENV`: `production`
        - `PORT`: `5000` (Optional, Railway sets this automatically, but good to be explicit)
        - `WEBHOOK_URL`: (If you have one)

4.  **Deploy**:
    - Railway will trigger a deployment. Wait for it to finish.
    - Once deployed, go to the **Settings** tab -> **Networking**.
    - Click "Generate Domain". This will give you the public URL for your backend (e.g., `https://backend-production.up.railway.app`).
    - **Copy this URL**. You will need it for the frontend.

## Step 2: Deploying the Frontend

1.  **Add a Second Service**:
    - In the *same* Railway project, click "New Service" -> "GitHub Repo".
    - Select the **same repository** (`ieee-match-making`) again.

2.  **Configure the Frontend Service**:
    - Click on the new service card.
    - Go to **Settings**.
    - Scroll down to the **Build** section.
    - Set the **Root Directory** to `/frontend`.
    - Railway should detect `package.json`.

3.  **Set Environment Variables**:
    - Go to the **Variables** tab.
    - Add the following variable:
        - `REACT_APP_API_URL`: Paste the **Backend URL** you copied in Step 1 (e.g., `https://backend-production.up.railway.app/api/v1`).
        - *Note: Ensure you append `/api/v1` if your frontend expects the base API path, or just the domain if it appends the path itself.*

4.  **Deploy**:
    - Railway will trigger a deployment.
    - Once deployed, go to the **Settings** tab -> **Networking**.
    - Click "Generate Domain". This is your live website URL!

## Step 3: Final Configuration

1.  **Update Backend CORS**:
    - Go back to your **Backend Service**.
    - Go to **Variables**.
    - Add or Update the `FRONTEND_URL` variable.
    - Set it to your **Frontend URL** (from Step 2, e.g., `https://frontend-production.up.railway.app`).
    - **Redeploy** the backend (Railway usually does this automatically when variables change).

## Troubleshooting

- **Build Failed?** Check the "Build Logs" in Railway. Ensure `npm install` runs correctly.
- **App Crashed?** Check the "Deploy Logs". Look for missing environment variables or port conflicts.
- **CORS Errors?** Ensure `FRONTEND_URL` in the Backend matches the actual Frontend URL exactly (https vs http, trailing slashes).
