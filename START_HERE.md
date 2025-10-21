# ⚡ 30-Second Setup

## You're Almost Ready! Just 2 Steps:

### Step 1: Get Your Free API Key (2 minutes)

1. Open this link: http://www.omdbapi.com/apikey.aspx
2. Enter your email
3. Click "Submit"
4. Check your email and click the activation link
5. Copy your API key

### Step 2: Add Your API Key (30 seconds)

1. Open `lib/main.dart` in VS Code
2. Press `Ctrl+G` (Windows) or `Cmd+G` (Mac)
3. Type `44` and press Enter (goes to line 44)
4. Replace `YOUR_API_KEY` with your actual key
5. Save the file (`Ctrl+S` or `Cmd+S`)

Example:
```dart
// BEFORE:
final String _apiKey = 'YOUR_API_KEY';

// AFTER (with your key):
final String _apiKey = 'abc12345';
```

## Run the App

In VS Code terminal, run:
```bash
flutter run -d chrome
```

That's it! The app will open in Chrome.

---

## Quick Test

Once the app opens, try typing: **Inception**

You should see:
- Movie poster
- Title: "Inception"
- Year: 2010
- IMDb rating: 8.8
- Full cast and plot

---

## Need Help?

- 📖 Full guide: See `README.md`
- 🔑 API key help: See `API_KEY_SETUP.md`
- 🚀 Detailed steps: See `QUICK_START.md`
- 📋 Project info: See `PROJECT_SUMMARY.md`

**You've got this! 🎯**
