# 🧪 MailMind Testing Guide

## 🚀 Server Started!

The development server should now be running. You'll see output like:

```
▲ Next.js 16.1.2
- Local:        http://localhost:3000
- Ready in 2.5s
```

---

## 🌐 Open the Application

**Main URL:** http://localhost:3000

---

## 📋 Testing Checklist

### 1. Test Login & Gmail Integration

1. Open: http://localhost:3000
2. Click **"Sign in with Google"**
3. Select your Google account
4. **Grant permissions** when asked:
   - ✅ Read emails
   - ✅ Send emails
5. You should see your inbox load

**Expected Result:** ✅ Emails appear in your inbox

---

### 2. Test Calendar Features

#### Navigate to Calendar:
```
http://localhost:3000/calendar
```

#### What to Test:

**A. Auto-Extraction (Main Feature)**
1. Wait for "🔍 Scanning emails..." message
2. AI will scan first 20 emails
3. Events automatically appear on calendar
4. Check console for: `✅ Auto-extracted X events`

**Expected Result:** ✅ Events from emails appear on calendar automatically

**B. Manual Event Creation**
1. Click **"+ Add Event"** button
2. Fill in:
   - Title: "Test Meeting"
   - Date: Tomorrow's date
   - Time: 2:00 PM
   - Type: Meeting
   - Reminder: 15 minutes
3. Click **"Add Event"**

**Expected Result:** ✅ Event appears on calendar

**C. Event Display**
1. Check calendar grid
2. Events should be color-coded:
   - 🔴 Red = Deadlines
   - 🔵 Blue = Meetings
   - 🟣 Purple = Appointments
   - 🟢 Green = Reminders
3. Click on an event
4. If it has an email link, it should navigate to that email

**Expected Result:** ✅ Events are color-coded and clickable

**D. Reminders (Advanced)**
1. Create an event for 2 minutes from now
2. Wait for reminder time
3. Popup should appear in bottom-right corner
4. Test "Snooze 15m" button
5. Test "Dismiss" button

**Expected Result:** ✅ Reminder popup appears at scheduled time

---

### 3. Test Team Collaboration Features

#### Navigate to Team:
```
http://localhost:3000/team
```

#### What to Test:

**A. Dashboard Tab**
1. Check metrics cards:
   - Total Pending
   - Overdue Tasks
   - Avg Response Rate
   - Team Members
2. View workload distribution bars
3. Read AI suggestions (if any)

**Expected Result:** ✅ Dashboard shows team metrics

**B. Assign Email**
1. Click **"+ Assign Email"** button
2. Select an email from dropdown
3. Click on a team member (Rahul, Anjali, or Priya)
4. Enter deadline when prompted (e.g., 2026-03-01)
5. Enter notes when prompted (e.g., "Please handle urgently")

**Expected Result:** ✅ Assignment appears in Assignments tab

**C. Assignments Tab**
1. Click **"Assignments"** tab
2. Find your assignment
3. Change status dropdown:
   - Assigned → In Progress → Completed
4. Add internal note:
   - Type: "@Anjali please review this"
   - Click "Add"

**Expected Result:** ✅ Status updates and notes appear

**D. Shared Inboxes Tab**
1. Click **"Shared Inboxes"** tab
2. See available inboxes:
   - Sales Team
   - Support Team
   - Project Alpha
3. Click on an inbox

**Expected Result:** ✅ Filters assignments by that inbox

**E. Team Members Tab**
1. Click **"Team Members"** tab
2. View team member cards
3. Check:
   - Active tasks count
   - Response rate
   - Workload level (Low/Medium/High)

**Expected Result:** ✅ Team member stats display

---

## 🎯 Key Features to Verify

### Calendar:
- ✅ Auto-extracts events from emails
- ✅ Shows events on calendar grid
- ✅ Color-coded by type
- ✅ Manual event creation works
- ✅ Reminders pop up at scheduled time
- ✅ Can snooze or dismiss reminders
- ✅ Click event → go to email

### Team:
- ✅ Dashboard shows real-time metrics
- ✅ Workload bars display correctly
- ✅ AI suggestions appear when needed
- ✅ Can assign emails to team members
- ✅ Status tracking works (4 statuses)
- ✅ Internal notes with timestamps
- ✅ @mentions in notes
- ✅ Shared inboxes filter assignments
- ✅ Team member cards show stats

---

## 🐛 Common Issues & Solutions

### Issue: "Module not found" error
**Solution:**
```bash
npm install
```

### Issue: Calendar not extracting events
**Check:**
1. GROQ_API_KEY is set in .env.local
2. Check browser console for errors
3. Try manually adding an event first

### Issue: Gmail not loading
**Check:**
1. Google OAuth credentials are correct
2. Redirect URI is exactly: `http://localhost:3000/api/auth/callback/google`
3. Your email is added as test user in Google Cloud Console

### Issue: "Invalid redirect URI"
**Solution:**
1. Go to Google Cloud Console
2. APIs & Services → Credentials
3. Edit OAuth client
4. Make sure redirect URI is: `http://localhost:3000/api/auth/callback/google`
5. No trailing slash!

### Issue: Team assignments not saving
**Check:**
1. Browser console for errors
2. Make sure you selected an email first
3. Try refreshing the page

---

## 📊 Expected Console Output

### Calendar Page:
```
🔍 Scanning 20 emails for events...
✅ Auto-extracted 5 events
```

### Team Page:
```
✅ Team data loaded
✅ 3 team members
✅ 0 active assignments
```

---

## 🎉 Success Criteria

You've successfully tested everything if:

1. ✅ Can sign in with Google
2. ✅ Emails load in inbox
3. ✅ Calendar auto-extracts events
4. ✅ Can add manual events
5. ✅ Reminders pop up
6. ✅ Can assign emails to team
7. ✅ Can change assignment status
8. ✅ Can add internal notes
9. ✅ Dashboard shows metrics
10. ✅ Workload bars display

---

## 📞 Quick Links

- **Main App:** http://localhost:3000
- **Calendar:** http://localhost:3000/calendar
- **Team:** http://localhost:3000/team
- **Features Page:** http://localhost:3000/features

---

## 🔄 Restart Server

If you need to restart:

```bash
# Stop: Press Ctrl+C in the terminal
# Start: npm run dev
```

---

## 📝 Notes

- Calendar scans first 20 emails on load
- Team has 3 default members (Rahul, Anjali, Priya)
- All data is stored in memory (resets on server restart)
- For production, replace with database

---

**Happy Testing! 🚀**

If you encounter any issues, check the browser console (F12) for error messages.
