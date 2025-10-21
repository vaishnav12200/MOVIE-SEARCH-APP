# 🔒 Security & Privacy Notice

## ⚠️ IMPORTANT: API Key Security

This project uses the OMDb API which requires an API key. To keep your API key private:

### ✅ What IS Committed to Git
- `.env.example` - Template file (safe to share)
- Source code without API keys
- Documentation
- Configuration files

### ❌ What is NOT Committed to Git
- `.env` - Your actual API key file (ignored by Git)
- `api_keys.dart` - Any API key files
- Build outputs
- IDE settings (`.vscode/`, `.idea/`)
- Cache files

## 🚀 For Contributors

If you clone this repo:

1. Copy `.env.example` to `.env`:
   ```bash
   cp .env.example .env
   ```

2. Get your own free API key from: http://www.omdbapi.com/apikey.aspx

3. Add your API key to `.env`:
   ```
   API_KEY=your_actual_key_here
   ```

4. Update `lib/main.dart` line 42 with your key (for now)

## 📝 Note

Currently, the API key is hardcoded in `lib/main.dart` for simplicity. 

For production apps, consider:
- Using `flutter_dotenv` package
- Environment variables
- Flutter's `--dart-define` flags
- Secure storage solutions

**Never commit your actual API key to a public repository!** 🔐
