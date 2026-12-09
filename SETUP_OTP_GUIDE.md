# OTP Setup Guide for BuyMore E-Commerce

This guide will help you configure real OTP delivery via Email or SMS.

---

## 📧 Option 1: Gmail Email OTP (RECOMMENDED - FREE)

### Step 1: Enable 2-Factor Authentication on Google
1. Open a browser and go to: **https://myaccount.google.com/**
2. Sign in with your Gmail account
3. Click **Security** in the left menu
4. Under "How you sign in to Google", find **2-Step Verification**
5. Click on it and follow the steps to enable it
   - You'll need to verify your phone number
6. ✅ 2-Step Verification is now enabled

### Step 2: Generate App Password
1. While still on the Google Account security page
2. In the search bar at the top, search for **"App Passwords"**
3. Click on **App Passwords** (you may need to scroll down)
4. Under "Select app", choose **Mail**
5. Under "Select device", choose **Other (Custom name)**
6. Type: `BuyMore Ecommerce`
7. Click **Generate**
8. ✅ A 16-character password will appear (with a space in the middle)

### Step 3: Copy the Password
The password looks like: `abcd efgh ijkl mnop`
- Copy it without the space: `abcdefghijklmnop`
- OR copy it with the space (both work)

### Step 4: Update Your .env File
Open the `.env` file in your project and update:
```
EMAIL_USERNAME=your_email@gmail.com
EMAIL_PASSWORD=abcdefghijklmnop
```

---

## 📱 Option 2: Twilio SMS OTP (For SMS Messages)

### Step 1: Sign Up for Twilio
1. Open a browser and go to: **https://www.twilio.com/**
2. Click **Sign Up** button
3. Enter your details:
   - Email, Password
   - Your name
4. Verify your email
5. Enter your phone number for verification

### Step 2: Get Your Credentials
1. After sign up, you'll see the Twilio Console
2. Look for these values in your console:

   **Account SID** (Copy this):
   - Found at: https://console.twilio.com/
   - Looks like: `ACxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx`

   **Auth Token** (Copy this):
   - Found at: https://console.twilio.com/
   - Click the "eye" icon to reveal it
   - Looks like: `xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx`

   **Phone Number** (Get a trial number):
   - Go to: https://console.twilio.com/us/develop/compose/sms-verification
   - Click **Get a trial phone number**
   - Copy the number (starts with +1, like `+1234567890`)

### Step 3: Update Your .env File
Open the `.env` file in your project and update:
```
TWILIO_ACCOUNT_SID=ACxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
TWILIO_AUTH_TOKEN=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
TWILIO_PHONE_NUMBER=+1234567890
```

---

## 🔄 After Configuration

### Step 1: Restart Your Flask App
1. Stop the current running Flask app (Ctrl+C in terminal)
2. Start it again:
   ```bash
   python app.py
   ```

### Step 2: Test OTP
1. Go to your website sign-in page
2. Click "Forgot Password?"
3. Enter your email or phone
4. Click "Send OTP"
5. ✅ Check your REAL email inbox or SMS messages!

---

## 🆘 Troubleshooting

### Gmail Not Working?
- Make sure you used an **App Password**, not your regular Gmail password
- Make sure **2-Step Verification** is enabled
- Check if you entered the password correctly in `.env`

### Twilio Not Working?
- Make sure you're using a **verified** phone number in Twilio
- Trial accounts can only send to your own verified phone number
- Check that your phone number starts with country code (e.g., +91 for India)

### Still Getting "Demo OTP"?
- Make sure you **restarted** the Flask app after editing `.env`
- Check the terminal for any error messages

---

## 📝 Quick Checklist

- [ ] Enabled 2-Step Verification on Google
- [ ] Generated Gmail App Password
- [ ] Updated `.env` file with email credentials
- [ ] OR: Signed up for Twilio
- [ ] OR: Got Twilio credentials
- [ ] Updated `.env` file with Twilio credentials
- [ ] Restarted Flask app
- [ ] Tested OTP delivery

---

Need help? Check the terminal output when sending OTP - it will show any errors!

