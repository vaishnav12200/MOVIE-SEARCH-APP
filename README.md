# 🎬 Movie Search Web App

A beautiful, minimal movie search web application built with Flutter that fetches movie data from the OMDb API (Open Movie Database).

## ✨ Features

- **Real-time Search**: Search for any movie by name
- **Rich Movie Details**: Displays movie poster, title, year, rating, plot, and more
- **Clean UI**: Modern, dark-themed interface optimized for web
- **Responsive Design**: Works great on different screen sizes
- **Loading States**: Shows loading indicators and error messages
- **Image Fallback**: Gracefully handles missing posters

## 🚀 Getting Started

### Prerequisites

- Flutter SDK installed on your machine
- An OMDb API key (free from [http://www.omdbapi.com/apikey.aspx](http://www.omdbapi.com/apikey.aspx))

### Installation

1. **Clone the repository or navigate to the project folder**

2. **Get your free OMDb API key:**
   - Visit [http://www.omdbapi.com/apikey.aspx](http://www.omdbapi.com/apikey.aspx)
   - Sign up for a free API key
   - Check your email for the API key and click the activation link

3. **Configure your API key:**
   
   **Option A: Using .env file (Recommended for development)**
   - The `.env` file already contains your API key
   - This file is ignored by Git for privacy
   
   **Option B: For sharing/deployment**
   - Copy `.env.example` to `.env`
   - Replace `YOUR_API_KEY_HERE` with your actual API key
   
   **Note:** For this project, the API key is currently hardcoded in `main.dart` (line 42).
   This works but isn't ideal for sharing code. The `.env` file is ready for future use.

4. **Install dependencies:**
   ```bash
   flutter pub get
   ```

5. **Run the app:**
   ```bash
   flutter run -d chrome
   ```
   Or for web server:
   ```bash
   flutter run -d web-server --web-port 8080
   ```

## 📦 Dependencies

- `http: ^1.2.0` - For making API requests to OMDb

## 🎯 How to Use

1. Launch the app in your browser
2. Type a movie name in the search bar (e.g., "Inception", "The Matrix", "Avengers")
3. Press Enter or click the "Search" button
4. View detailed information about the movie including:
   - Movie poster
   - Title
   - Release year
   - IMDb rating
   - Runtime
   - Genre
   - Director
   - Cast
   - Plot summary

## 🌐 API Information

This app uses the [OMDb API](http://www.omdbapi.com/) (Open Movie Database), which provides:
- Movie information
- Poster images
- IMDb ratings
- Cast and crew details
- Plot summaries

**Free tier includes:** 1,000 daily requests

## 🎨 Tech Stack

- **Framework**: Flutter (Web)
- **Language**: Dart
- **API**: OMDb API
- **HTTP Client**: http package
- **UI**: Material Design 3 with custom dark theme

## 📱 Screenshots

The app features:
- Centered layout with maximum width constraint for optimal viewing
- Dark theme with purple accent colors
- Smooth animations and transitions
- Error handling with user-friendly messages

## 🔧 Project Structure

```
lib/
  └── main.dart          # Main application file with all UI and logic
```

## 💡 Tips

- Try searching for popular movies like "Titanic", "Star Wars", "Pulp Fiction"
- The search is case-insensitive
- You can search by exact movie titles
- If a movie has multiple versions, it typically returns the most popular one

## 🤝 Contributing

Feel free to fork this project and make improvements!

## 📄 License

This project is open source and available under the MIT License.

## 🙏 Acknowledgments

- OMDb API for providing free movie data
- Flutter team for the amazing framework
