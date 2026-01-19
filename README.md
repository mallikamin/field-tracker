# 📍 Field Tracker

A simple, free location tracking system for field teams. Track your team's location in real-time with customizable intervals.

## Features

- ✅ **Mobile PWA** - Install on any phone as an app
- ✅ **Customizable Intervals** - 5 min, 15 min, 1 hour, or 3 hours per employee
- ✅ **Admin Dashboard** - Live map view with filtering
- ✅ **Firebase Backend** - Free tier handles most use cases
- ✅ **GitHub Pages Hosting** - Free, easy deployment
- ✅ **No server required** - Runs entirely on Firebase

---

## 🚀 Quick Setup (15 minutes)

### Step 1: Firebase Setup

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Click **"Create a project"** → Name it (e.g., "field-tracker")
3. Disable Google Analytics (optional) → Create Project

**Enable Firestore:**
1. In Firebase Console → Click **"Build"** → **"Firestore Database"**
2. Click **"Create database"**
3. Choose **"Start in test mode"** → Select closest region → Enable

**Get your config:**
1. Click the gear icon ⚙️ → **"Project settings"**
2. Scroll down to "Your apps" → Click **Web icon** `</>`
3. Register app (name doesn't matter)
4. Copy the `firebaseConfig` object - you'll need these values:

```javascript
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "your-project.firebaseapp.com",
  projectId: "your-project-id",
  storageBucket: "your-project.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123:web:abc123"
};
```

### Step 2: Update Config in Files

Open these files and replace the `FIREBASE_CONFIG` with your values:

1. `mobile/index.html` (line ~270)
2. `admin/index.html` (line ~330)

### Step 3: Deploy to GitHub Pages

1. Create a new GitHub repository
2. Upload the entire `field-tracker` folder contents
3. Go to repo **Settings** → **Pages**
4. Source: **"Deploy from a branch"**
5. Branch: **main** → folder: **/ (root)** → Save
6. Wait 1-2 minutes for deployment

Your URLs will be:
- **Mobile App**: `https://yourusername.github.io/repo-name/mobile/`
- **Admin Dashboard**: `https://yourusername.github.io/repo-name/admin/`

---

## 📱 Mobile App Setup (for field staff)

1. Open the mobile app URL on their phone
2. Fill in:
   - Employee ID (unique identifier)
   - Full Name
   - Department/Designation
   - Tracking Interval (how often to send location)
3. Click **"Register & Start"**
4. Allow location permission when prompted
5. **IMPORTANT**: Install as PWA for best results:
   - **Android**: Chrome menu → "Install app" or "Add to Home screen"
   - **iOS**: Safari share button → "Add to Home Screen"

### Important Notes for Field Staff:
- Keep the app open or installed as PWA
- Location tracking works when app is in foreground
- Battery saver modes may interfere - add app to exceptions
- Poor GPS signal indoors - best results outdoors

---

## 🖥️ Admin Dashboard

Features:
- **Live Map** - See all employees on dark-themed map
- **Search** - Find employees by name/ID
- **Filter by Department** - Quick filtering
- **Filter by Status** - Online/Offline
- **Click employee** - Pan to location, see details
- **Real-time updates** - No need to refresh

---

## 🔒 Security (IMPORTANT for Production)

The default setup uses **test mode** which allows anyone to read/write. For production:

### Set up Firestore Security Rules:

1. Firebase Console → Firestore → **Rules** tab
2. Replace with:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Employees collection
    match /employees/{empId} {
      // Anyone can read (for admin dashboard)
      allow read: if true;
      // Only the device can write their own data
      allow write: if true; // Tighten this with authentication
    }
    
    // Locations collection
    match /locations/{docId} {
      allow read: if true;
      allow write: if true;
    }
    
    // Test logs
    match /test_logs/{docId} {
      allow read, write: if true;
    }
  }
}
```

For better security, implement Firebase Authentication.

---

## 📁 File Structure

```
field-tracker/
├── mobile/
│   ├── index.html      # Mobile app (all-in-one)
│   ├── sw.js           # Service worker for PWA
│   ├── manifest.json   # PWA manifest
│   └── icon.svg        # App icon
├── admin/
│   └── index.html      # Admin dashboard
└── README.md           # This file
```

---

## 🔧 Customization

### Change Default Map Center (Admin Dashboard)

In `admin/index.html`, find:
```javascript
center: [31.5204, 74.3587], // Default to Lahore
```

Change to your city's coordinates.

### Add More Tracking Intervals

In `mobile/index.html`, find the `.interval-selector` div and add options:
```html
<div class="interval-option" data-interval="30">30m</div>
```

### Change Theme Colors

Both files use CSS variables at the top:
```css
:root {
    --accent: #22c55e;  /* Green - change to your brand color */
    ...
}
```

---

## ❓ Troubleshooting

### "Location permission denied"
- Check browser settings → Site settings → Location
- On iOS: Settings → Safari → Location → Allow

### Location not updating
- Check if app is in foreground (web limitation)
- Check battery saver isn't restricting app
- Try manual "📍 Now" button to test

### Firebase errors
- Check console for specific error message
- Verify config values are correct
- Check Firestore rules aren't blocking

### PWA not installing
- Must be served over HTTPS (GitHub Pages handles this)
- Check manifest.json is accessible
- Some browsers need multiple visits before showing install prompt

---

## 📊 Firebase Free Tier Limits

| Resource | Free Limit | Enough For |
|----------|------------|------------|
| Firestore Reads | 50,000/day | ~50 employees with 1000 reads/day each |
| Firestore Writes | 20,000/day | ~100 employees updating every 15 min |
| Storage | 1 GB | Plenty for location data |

For larger teams, upgrade to Blaze plan (pay-as-you-go).

---

## 🆘 Support

This is a simple self-hosted solution. For issues:
1. Check browser console for errors (F12 → Console)
2. Verify Firebase config is correct
3. Test Firebase connection with "🔥 Test" button in mobile app

---

## License

MIT - Use freely for personal or commercial purposes.
