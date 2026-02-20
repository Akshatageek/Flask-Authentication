# Deployment Guide for Flask Auth App

## Step 1: Push to GitHub

### 1.1 Create a GitHub Repository
1. Go to https://github.com/new
2. Create a new repository named `Flask_Auth`
3. Make it **Public**
4. Do NOT initialize with README (we already have one)
5. Click "Create repository"

### 1.2 Push Your Code to GitHub

After creating the repository, you'll see push instructions. Run these commands in the Flask_Auth folder:

```powershell
cd "e:\E Drive Data\flask_project\Flask_Auth"

# Add the remote repository (replace with YOUR GitHub URL)
git remote add origin https://github.com/YOUR_USERNAME/Flask_Auth.git

# Rename branch to main (if needed)
git branch -M main

# Push the code to GitHub
git push -u origin main
```

**After these commands, your code will be on GitHub!**

---

## Step 2: Deploy on Render

### 2.1 Prepare Your App
✅ Done! Your app is already configured:
- `Procfile` sets up gunicorn
- `requirements.txt` includes all dependencies
- `app.py` configured for production

### 2.2 Deploy on Render

1. Go to https://render.com and sign up/login
2. Click **"New +"** button
3. Select **"Web Service"**
4. Click **"Connect"** next to your Flask_Auth GitHub repository
   - If you don't see it, click "Configure account" and authorize Render
5. Fill in the deployment settings:

| Setting | Value |
|---------|-------|
| **Name** | flask-auth (or your choice) |
| **Environment** | Python 3 |
| **Build Command** | `pip install -r requirements.txt` |
| **Start Command** | `gunicorn app:app` |
| **Instance Type** | Free |

6. Click **"Create Web Service"**
7. Wait for deployment (2-3 minutes)

### 2.3 Get Your Live URL
- Once deployment is complete, you'll see your live URL at the top
- It will look like: `https://flask-auth-xxxxx.onrender.com`

---

## Test Your Deployed App

1. Open your Render URL in browser
2. Go to `/register` endpoint
3. **Test validation:**
   - Try submitting empty form → Should show "Name is required"
   - Fill only name → Should show "Email is required"
   - Fill name & email, no password → Should show "Password is required"
   - Fill all with short password (< 6 chars) → Should show password length error
   - Register with all valid info → Should work!

---

## What You Need to Submit in Google Form

1. **Full Name**: Your name
2. **Roll Number**: Your roll number
3. **Section**: Your section
4. **GitHub Repository URL**: `https://github.com/YOUR_USERNAME/Flask_Auth`
5. **Render Deployed URL**: `https://flask-auth-xxxxx.onrender.com`

Form Link: https://forms.gle/4v8Zd8yFAL8Vh76H7

---

## Troubleshooting

**Issue: Repository not showing in Render**
- Go to Render, click your profile → Authorized Applications
- Click configure next to GitHub
- Grant access to the Flask_Auth repository

**Issue: Build fails on Render**
- Check the deployment logs in Render dashboard
- Ensure `requirements.txt` and `Procfile` are in the root directory

**Issue: App runs locally but not on Render**
- Make sure `debug=False` in production
- Check that `host='0.0.0.0'` is set in app.run()

**Issue: Database errors**
- Render uses ephemeral storage, so database resets on each deploy
- This is fine for testing; users can create new accounts after each deploy

---

## Summary of Fixes Made

✅ **Backend Validation** added to `/register` route:
- Name cannot be empty
- Email cannot be empty
- Email must be unique
- Password cannot be empty
- Password must be at least 6 characters

✅ **Frontend** updated to display error messages

✅ **Production Configuration** for Render deployment

✅ **Requirements.txt** cleaned up with only needed packages

✅ **README.md** created with complete documentation

✅ **Git repository** initialized and committed
