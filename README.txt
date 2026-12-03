# AI Sinhala Subtitles — Android Edition v1

## What this first version does
- Runs as an Android-friendly Progressive Web App (PWA) in Chrome.
- Accepts a video/audio file up to 25 MB.
- Sends the file to Groq Whisper for multilingual speech recognition and timestamps.
- Sends subtitle segments to Gemini for Sinhala translation.
- Shows a subtitle preview and exports an `.srt` file.

## Current limitations
- This is a first prototype, not a native APK.
- It needs internet and API keys from Groq and Google AI Studio.
- Free-tier quotas and availability can change; "free" does not mean unlimited.
- Do not upload private or sensitive videos. Audio/transcript data is processed by the API providers under their terms.
- V1 supports files up to 25 MB and exports SRT only. MP4 subtitle burning, long-video chunking, and an offline model are planned for later versions.
- API keys are entered into the page and kept in memory only; they are not saved by this app. Since API calls are made from the browser, use this only for personal testing and never publish a copy with your keys.

## API keys
1. Groq: https://console.groq.com/keys
2. Google AI Studio: https://aistudio.google.com/app/apikey

The app currently uses:
- Groq endpoint: `https://api.groq.com/openai/v1/audio/transcriptions`
- Groq model: `whisper-large-v3`
- Gemini model: `gemini-2.5-flash`

Check each provider's current terms, pricing, and free-tier limits before use.

## Run / install on Android
A PWA must be served from HTTPS to be installable. Easiest path:
1. Upload the contents of this folder to a private GitHub repository.
2. Enable GitHub Pages for the repository (Settings → Pages → deploy from branch).
3. Open the generated HTTPS Pages address in Chrome on Android.
4. Chrome menu (⋮) → Install app / Add to Home screen.

You can also host these files on any HTTPS static host. Do not put API keys in the source files.

## Files
- `index.html`: app interface and processing logic
- `manifest.json`: installable app metadata
- `sw.js`: app shell cache
- `icon.svg`: app icon
