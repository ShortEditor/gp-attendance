# Firebase Setup Guide for GP Dharmavaram Attendance System

## Step 1: Create Firebase Project (5 minutes)

1. Go to https://console.firebase.google.com/
2. Click "Add project"
3. Project name: "GP-Dharmavaram-Attendance"
4. Disable Google Analytics (not needed)
5. Click "Create Project"

## Step 2: Set Up Realtime Database

1. In left sidebar, click "Build" → "Realtime Database"
2. Click "Create Database"
3. Choose location: **Asia Southeast (Singapore)** (closest to India)
4. Start in **TEST MODE** (we'll secure it later)
5. Click "Enable"

## Step 3: Get Your Firebase Configuration

1. Click the gear icon (⚙️) next to "Project Overview"
2. Click "Project settings"
3. Scroll down to "Your apps"
4. Click the **Web icon** (</>)
5. App nickname: "Attendance-Web"
6. Click "Register app"
7. **COPY THE CONFIG** - it looks like this:

```javascript
const firebaseConfig = {
  apiKey: "AIzaSy...",
  authDomain: "gp-dharmavaram-attendance.firebaseapp.com",
  databaseURL: "https://gp-dharmavaram-attendance-default-rtdb.asia-southeast1.firebasedatabase.app",
  projectId: "gp-dharmavaram-attendance",
  storageBucket: "gp-dharmavaram-attendance.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abc123"
};
```

## Step 4: Update the HTML File

Open `attendance-firebase-system.html` and find this section (around line 200):

```javascript
// 🔥 REPLACE THIS WITH YOUR FIREBASE CONFIG
const firebaseConfig = {
  apiKey: "YOUR_API_KEY_HERE",
  authDomain: "YOUR_PROJECT.firebaseapp.com",
  databaseURL: "https://YOUR_PROJECT.firebaseio.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_PROJECT.appspot.com",
  messagingSenderId: "YOUR_SENDER_ID",
  appId: "YOUR_APP_ID"
};
```

**Replace it with YOUR config from Step 3!**

## Step 5: Security Rules (Important!)

1. In Firebase Console, go to "Realtime Database"
2. Click "Rules" tab
3. Replace with these rules:

```json
{
  "rules": {
    "subjects": {
      ".read": "auth != null",
      ".write": "auth != null && root.child('users').child(auth.uid).child('type').val() === 'admin'"
    },
    "timetable": {
      ".read": "auth != null",
      ".write": "auth != null && root.child('users').child(auth.uid).child('type').val() === 'admin'"
    },
    "students": {
      ".read": "auth != null",
      ".write": "auth != null && root.child('users').child(auth.uid).child('type').val() === 'admin'"
    },
    "users": {
      ".read": "auth != null && root.child('users').child(auth.uid).child('type').val() === 'admin'",
      ".write": "auth != null && root.child('users').child(auth.uid).child('type').val() === 'admin'"
    },
    "facultyMap": {
      ".read": "auth != null",
      ".write": "auth != null && root.child('users').child(auth.uid).child('type').val() === 'admin'"
    },
    "attendance": {
      ".read": "auth != null",
      ".write": "auth != null"
    }
  }
}
```

4. Click "Publish"

## Step 6: Enable Authentication

1. In left sidebar, click "Build" → "Authentication"
2. Click "Get started"
3. Click "Email/Password"
4. Toggle "Enable"
5. Click "Save"

## Step 7: Create Admin User

1. Still in Authentication page
2. Click "Users" tab
3. Click "Add user"
4. Email: `admin@gpdvaram.edu` (or any email you want)
5. Password: `admin123` (change this!)
6. Click "Add user"
7. **COPY THE USER UID** (it looks like: `abc123def456...`)

## Step 8: Set Admin in Database

1. Go back to "Realtime Database"
2. Click "Data" tab
3. Click the **+** icon at root level
4. Name: `users`
5. Click the **+** next to `users`
6. Name: (paste the UID from Step 7)
7. Click **+** next to the UID
8. Add these fields:
   - username: `admin`
   - password: `admin123`
   - name: `System Administrator`
   - type: `admin`
   - email: `admin@gpdvaram.edu`

Should look like:
```
users
  └─ abc123def456 (your UID)
      ├─ username: "admin"
      ├─ password: "admin123"
      ├─ name: "System Administrator"
      ├─ type: "admin"
      └─ email: "admin@gpdvaram.edu"
```

## Step 9: Deploy Your Application

### Option A: Firebase Hosting (Recommended - FREE)

1. Install Firebase CLI:
```bash
npm install -g firebase-tools
```

2. Login to Firebase:
```bash
firebase login
```

3. In your project folder:
```bash
firebase init hosting
```
- Select your project
- Public directory: type `.` (current directory)
- Single-page app: Yes
- Overwrite index.html: No

4. Deploy:
```bash
firebase deploy
```

5. Your app will be live at: `https://gp-dharmavaram-attendance.web.app`

### Option B: Just Open the HTML File

- Simply open `attendance-firebase-system.html` in Chrome
- Works from any computer!
- Data syncs across all devices

## Step 10: Test It!

1. Open the application
2. Login Type: **Admin**
3. Username: `admin`
4. Password: `admin123`
5. You should see all tabs!

## Create Faculty Accounts

1. Login as admin
2. Go to "User Management" tab
3. Create accounts for each faculty member
4. They can login with Login Type: **User**

## 🎉 You're Done!

Now all faculty can:
- Access from any device
- Login with their credentials
- Mark attendance
- Data syncs in real-time across all devices!

## Pricing (Don't Worry - It's FREE for you!)

Firebase Free Tier (Spark Plan):
- ✅ 1GB Storage
- ✅ 10GB/month Downloads
- ✅ 100 simultaneous connections
- ✅ Unlimited users

**For 50-100 faculty members marking attendance daily, you'll use about 5% of free quota!**

## Support

If you need help:
1. Check Firebase Console for errors
2. Open browser Console (F12) to see error messages
3. Make sure Firebase config is correctly pasted

## Important Notes

- First time? Firebase setup takes 5-10 minutes
- ALWAYS use HTTPS (Firebase requires it)
- Keep your Firebase config secret (don't share publicly)
- Change admin password after first login!
