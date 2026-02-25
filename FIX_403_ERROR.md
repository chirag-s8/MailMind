# 🔧 Fix: Error 403 - Access Denied

## What Happened?

You got this error because:
- Your OAuth app is in "Testing" mode
- Your email is not added as a test user
- Google blocks access for security

## ✅ Quick Fix (2 minutes):

### Step 1: Go to OAuth Consent Screen

**Click this link:**
```
https://console.cloud.google.com/apis/credentials/consent
```

### Step 2: Add Test User

1. You'll see your "MailMind" app
2. Scroll down to **"Test users"** section
3. Click **"+ ADD USERS"** button
4. Enter your email address (the one you're signing in with)
5. Click **"SAVE"**

### Step 3: Try Again

1. Go back to: http://localhost:3000
2. Click "Sign in with Google"
3. It should work now!

---

## 🎯 What Email to Add?

Add the SAME email you're using to sign in to MailMind.

For example:
- If signing in with: `yourname@gmail.com`
- Add test user: `yourname@gmail.com`

---

## ✅ Verification

After adding test user, you should see:

```
Test users
yourname@gmail.com
```

---

## 🔄 If Still Not Working:

### Check These:

1. **Email matches?**
   - Test user email = Sign in email

2. **Saved changes?**
   - Click "SAVE" after adding user

3. **Try incognito mode**
   - Open browser in incognito/private mode
   - Go to http://localhost:3000
   - Sign in again

4. **Clear browser cache**
   - Clear cookies for localhost:3000
   - Try again

---

## 📝 Alternative: Publish App

If you want ANYONE to use it (not recommended for testing):

1. Go to OAuth consent screen
2. Click **"PUBLISH APP"**
3. Click **"Confirm"**

But for testing, just add yourself as test user!

---

## 🎉 After Fix:

Once you add yourself as test user:

1. ✅ Sign in will work
2. ✅ Gmail access granted
3. ✅ Emails will load
4. ✅ Calendar and Team features work

---

**Go add yourself as test user now, then try signing in again!** 🚀
