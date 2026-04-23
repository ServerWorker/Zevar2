# Backend Deployment on Render

This backend is ready to be hosted on [Render](https://render.com/).

## Steps to Deploy

1. **Create a new Web Service**:
   - Log in to your Render dashboard.
   - Click **New** -> **Web Service**.
   - Connect your GitHub repository.
   - Select the repository containing this project.

2. **Configure the Service**:
   - **Name**: `zevar-backend` (or any name you prefer).
   - **Root Directory**: `backend` (Crucial! Since the backend is in a subfolder).
   - **Environment**: `Node`.
   - **Build Command**: `npm install`.
   - **Start Command**: `npm start`.

3. **Environment Variables**:
   Click on the **Environment** tab and add the following variables:
   - `SUPABASE_URL`: Your Supabase project URL.
   - `SUPABASE_ANON_KEY`: Your Supabase anonymous key.
   - `PORT`: `10000` (Render's default, though it will automatically assign one if not set).

4. **Health Check (Optional)**:
   - Render might ask for a health check path. You can use `/api/health`.

## After Deployment
Once the deployment is successful, Render will provide you with a URL (e.g., `https://zevar-backend.onrender.com`).

**Please provide this URL to me so I can connect the frontend to it.**
