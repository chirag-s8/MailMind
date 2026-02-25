# 🚀 Start MailMind - Quick Instructions

## ✅ What's Already Done:

1. ✓ Dependencies installed
2. ✓ Groq API key added
3. ✓ NextAuth secret generated

## ⚠️ What You Need to Do:

### Add Google OAuth Credentials

You need to add your Google OAuth credentials to `.env.local`:

1. **If you already have them:**
   - Open `.env.local`
   - Replace these lines:
     ```
     GOOGLE_CLIENT_ID=your_google_client_id_here
     GOOGLE_CLIENT_SECRET=your_google_client_secret_here
     ```
   - With your actual credentials

2. **If you DON'T have them:**
   - Follow the guide in `GOOGLE_OAUTH_SETUP.md`
   - It takes about 5 minutes
   - You'll get Client ID and Secret from Google Cloud Console

## 🚀 Start the App:

Once you've added Google credentials:

```bash
npm run dev
```

Then open: **http://localhost:3000**

## 🧪 Test the New Features:

### Calendar (Auto-extracts events from emails):
```
http://localhost:3000/calendar
```
- Wait for auto-extraction
- Events appear automatically
- Click "+ Add Event" to add manually
- Reminders pop up at scheduled time

### Team Collaboration:
```
http://localhost:3000/team
```
- View dashboard metrics
- Assign emails to team members
- Track status and add notes
- See AI workload suggestions

## 📝 Your Current .env.local Status:

```
✅ GROQ_API_KEY - Added (for AI features)
✅ NEXTAUTH_SECRET - Generated
✅ NEXTAUTH_URL - Set to localhost:3000
❌ GOOGLE_CLIENT_ID - Need to add
❌ GOOGLE_CLIENT_SECRET - Need to add
```

## 🆘 Quick Help:

**Can't find Google credentials?**
- Check if you have them in another `.env` file
- Or follow `GOOGLE_OAUTH_SETUP.md` to create new ones

**Want to test without Gmail?**
- You can't - the app requires Gmail authentication
- But setup only takes 5 minutes!

## 🎯 Next Step:

**Add your Google OAuth credentials to `.env.local`, then run:**

```bash
npm run dev
```

That's it! 🎉
