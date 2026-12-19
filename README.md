# HISHH Malayalam Voice Assistant

## Project files
- `index.html` — responsive Malayalam voice/chat interface
- `api/chat.js` — Vercel serverless endpoint; keeps the API key on the server

## Deploy to Vercel
1. Upload this project to a GitHub repository.
2. Import the repository into Vercel.
3. In Vercel → Project Settings → Environment Variables, add:
   - Name: `ANTHROPIC_API_KEY`
   - Value: your Anthropic API key
4. Redeploy the project after adding the variable.
5. Open the HTTPS deployment URL in Chrome on Android and allow microphone access.

## Notes
- Do not put the API key in `index.html`.
- Malayalam speech recognition uses the browser Web Speech API (`ml-IN`), which is best supported in Chrome.
- Malayalam speech output depends on voices installed on the device. If needed, install/download Malayalam in Google Text-to-Speech settings.
- The text chat can still be used if speech recognition is unavailable.
