# Deploy to Vercel - Step-by-Step Guide

## Option 1: Deploy via CLI (Fastest)

### Prerequisites
- Node.js and npm installed
- Vercel CLI installed: `npm install -g vercel`
- GitHub account (optional but recommended)

### Steps

1. **Login to Vercel**
```bash
vercel login
```

2. **Deploy from project root**
```bash
cd "C:\Users\Akshat\Desktop\New folder"
vercel
```

3. **Answer the prompts:**
   - Project name: `timetable-generator` (or your preferred name)
   - Directory to deploy: `.` (current directory)
   - Settings: Use defaults or customize

4. **Vercel will:**
   - Build the project (`npm run build`)
   - Deploy to Vercel CDN
   - Give you a live URL

---

## Option 2: Deploy via GitHub (Recommended)

### Steps

1. **Push code to GitHub**
```bash
cd "C:\Users\Akshat\Desktop\New folder"
git init
git add .
git commit -m "Initial commit: Timetable Generator"
git remote add origin https://github.com/YOUR-USERNAME/timetable-generator.git
git branch -M main
git push -u origin main
```

2. **Connect to Vercel**
   - Go to https://vercel.com/new
   - Click "Import Git Repository"
   - Select your GitHub repo
   - Click "Import"

3. **Configure Vercel Project**
   - Framework: `Vite`
   - Build Command: `npm run build` (should auto-detect)
   - Output Directory: `dist` (should auto-detect)
   - Install Command: `npm install`

4. **Set Environment Variables** (in Vercel Dashboard)
   - Click "Environment Variables"
   - Add: `VITE_API_URL` = `http://localhost:8000` (for dev) or your backend URL
   - Click "Save"

5. **Deploy**
   - Click "Deploy"
   - Wait for build to complete (~2-3 minutes)
   - You'll get a live URL

---

## Option 3: Deploy Backend to Vercel (Python/FastAPI)

Vercel also supports Python serverless functions. To deploy the backend:

1. **Create `api/index.py`** in root directory:
```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
async def root():
    return {"message": "Backend API"}
```

2. **Create `vercel.json` for backend** (if deploying separately):
```json
{
  "buildCommand": "pip install -r backend/requirements.txt",
  "env": {
    "MONGODB_URI": "@mongodb_uri"
  }
}
```

3. **Deploy backend separately**:
```bash
vercel --cwd backend
```

Note: MongoDB requires a connection string. Use MongoDB Atlas for cloud database.

---

## After Deployment

### Update API URLs
Once deployed, update axios calls in components to use the deployed backend:

In `src/services/api.js` or component files:
```javascript
// Before (local):
const API_URL = "http://localhost:8000";

// After (deployed):
const API_URL = process.env.VITE_API_URL || "http://localhost:8000";
```

### Frontend + Backend Together
Best approach:
1. Deploy frontend to Vercel
2. Deploy backend to Railway, Render, or Heroku
3. Update `VITE_API_URL` to backend's deployed URL
4. Frontend calls backend API over HTTPS

---

## Troubleshooting

### Build fails with "out of memory"
- Vercel has limited resources; clear cache and retry:
```bash
vercel --prod --force
```

### 404 errors on routes
- Vercel automatically rewrites SPA routes. Already configured in `vercel.json`

### API calls fail
- Check `VITE_API_URL` environment variable
- Ensure backend CORS allows Vercel domain
- Backend CORS in `backend/app.py`:
```python
origins = [
    "http://localhost:5173",
    "https://your-vercel-app.vercel.app",  # Add your Vercel domain
]
```

### Cannot connect to MongoDB locally
- Use MongoDB Atlas (cloud) instead of local MongoDB
- Add connection string as environment variable

---

## Quick Deploy Commands

### Deploy frontend only (Vercel)
```bash
npm run build
vercel --prod
```

### Deploy with GitHub (auto-deploy on push)
1. Connect GitHub repo to Vercel
2. Every `git push` auto-deploys

### Custom domain
In Vercel Dashboard → Settings → Domains → Add custom domain

---

## Your Deployed URLs will be:

- **Frontend**: `https://your-project-name.vercel.app`
- **Backend**: `https://your-backend.vercel.app` (if deployed to Vercel)

---

## Next Steps

1. Run: `vercel login`
2. Run: `vercel` (from project root)
3. Follow the prompts
4. Your site will be live in minutes!

---

**Need help?**
- Vercel Docs: https://vercel.com/docs
- FastAPI on Vercel: https://vercel.com/docs/functions/python
- GitHub Integration: https://vercel.com/docs/git
