# 🎯 Quick Start Guide

## Run the App in 3 Steps

### 1️⃣ Get Your API Key
See [API_KEY_SETUP.md](API_KEY_SETUP.md) for detailed instructions.

Quick version:
- Visit http://www.omdbapi.com/apikey.aspx
- Sign up for free
- Check email and activate
- Add key to `lib/main.dart` (line 44)

### 2️⃣ Install Dependencies
Open terminal in the project folder and run:
```bash
flutter pub get
```

### 3️⃣ Run the App
For Chrome browser:
```bash
flutter run -d chrome
```

For web server (accessible at http://localhost:8080):
```bash
flutter run -d web-server --web-port 8080
```

## 🎬 Try These Movies

Once the app is running, try searching for:
- **Inception** - Great test for detailed movie info
- **The Matrix** - Iconic sci-fi film
- **Avengers** - Superhero blockbuster
- **Titanic** - Classic romance/drama
- **Pulp Fiction** - Cult classic
- **The Shawshank Redemption** - Highest rated on IMDb

## 💡 Features to Try

1. **Search by exact title** - Type the full movie name
2. **Press Enter** - Quick search without clicking button
3. **View all details** - Poster, rating, cast, plot, etc.
4. **Try invalid names** - See error handling in action

## 🐛 Troubleshooting

**App won't run?**
- Make sure Flutter is installed: `flutter doctor`
- Check you're in the project directory

**No results found?**
- Check your API key is correctly added
- Make sure your API key is activated
- Try searching for popular movies first

**Images not loading?**
- Some older movies may not have poster images
- The app will show a placeholder icon instead

## 📱 Viewing on Mobile

To view the web app on your phone:
1. Run: `flutter run -d web-server --web-port 8080 --web-hostname 0.0.0.0`
2. Find your computer's IP address
3. On your phone, visit: `http://YOUR_IP:8080`

Example: `http://192.168.1.100:8080`

---

**Enjoy searching for movies! 🍿**
