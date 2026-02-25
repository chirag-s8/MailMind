# 🚀 Quick Start Guide - MailMind

## ✅ Step 1: Install Dependencies (DONE ✓)

Dependencies are already installed!

## 🔑 Step 2: Set Up Environment Variables

Edit `.env.local` file and add your API keys:

### Required Keys:

1. **GROQ_API_KEY** (Required for Calendar & AI features)
   - Get free key: https://console.groq.com/keys
   - Sign up → Create API Key → Copy

2. **GOOGLE_CLIENT_ID & GOOGLE_CLIENT_SECRET** (Required for Gmail)
   - Go to: https://console.cloud.google.com/
   - Create project → Enable Gmail API
   - Create OAuth credentials
   - Copy Client ID and Secret

3. **NEXTAUTH_SECRET** (Required for authentication)
   - Generate with: `openssl rand -base64 32`
   - Or use any random 32+ character string

### Optional Keys:

4. **GEMINI_API_KEY** (Optional - for Gemini sidebar)
   - Get from: https://makersuite.google.com/app/apikey

## 🚀 Step 3: Start the Application

```bash
npm run dev
```

## 🌐 Step 4: Open in Browser

Visit: **http://localhost:3000**

## 📋 Step 5: Test Features

### Test Calendar:
1. Sign in with Google
2. Go to: http://localhost:3000/calendar
3. Wait for auto-extraction (scans first 20 emails)
4. Click "+ Add Event" to manually add
5. Events appear on calendar
6. Reminders pop up at scheduled time

### Test Team Collaboration:
1. Go to: http://localhost:3000/team
2. View Dashboard tab (metrics, workload, AI suggestions)
3. Click "+ Assign Email"
4. Select email and team member
5. View in Assignments tab
6. Change status, add notes
7. Check Shared Inboxes tab
8. View Team Members tab

## 🐛 Troubleshooting

### "Module not found" errors
```bash
npm install
```

### "API key not found" errors
- Check `.env.local` has all required keys
- Restart dev server after adding keys

### Gmail not working
- Check Google OAuth credentials
- Make sure redirect URI is: http://localhost:3000/api/auth/callback/google

### Calendar not extracting events
- Check GROQ_API_KEY is set
- Check console for errors
- Try manually adding an event first

## 📊 What to Expect

### Calendar Page:
- Auto-scans emails for events
- Shows "Scanning emails..." message
- Extracts meetings, deadlines, appointments
- Displays in month view
- Color-coded by type
- Click event → go to email
- Reminders pop up bottom-right

### Team Page:
- Dashboard with 4 metrics cards
- Workload bars per member
- AI suggestions for redistribution
- Assignments list with status
- Internal notes with timestamps
- Shared inboxes
- Team member cards

## 🎯 Quick Test Checklist

- [ ] App starts without errors
- [ ] Can sign in with Google
- [ ] Inbox loads emails
- [ ] Calendar page opens
- [ ] Events auto-extract from emails
- [ ] Can add manual event
- [ ] Team page opens
- [ ] Can assign email to member
- [ ] Can change assignment status
- [ ] Can add internal notes
- [ ] Dashboard shows metrics
- [ ] Workload bars display

## 🆘 Need Help?

Check these files:
- `ENHANCED_FEATURES_SUMMARY.md` - Feature details
- `README.md` - Project overview
- Console logs for errors

## 🎉 You're Ready!

Once environment variables are set, just run:

```bash
npm run dev
```

And visit: **http://localhost:3000**

Happy testing! 🚀
