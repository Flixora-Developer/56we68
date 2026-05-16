# JARVIS AI

**Project:** JARVIS AI  
**Owner:** Amar Gupta  
**Default address:** Sir  

A cinematic, single-file voice assistant with a futuristic HUD interface. Open `index.html` in a modern browser—no build step required.

![Stack](https://img.shields.io/badge/HTML-CSS-JS-blue) ![Speech](https://img.shields.io/badge/Web_Speech_API-enabled-green)

---

## Table of Contents

1. [Quick Start](#quick-start)
2. [Setup Guide](#setup-guide)
3. [API Key Instructions](#api-key-instructions)
4. [Browser Permissions](#browser-permissions)
5. [Supported Browsers](#supported-browsers)
6. [Features: Browser vs Desktop](#features-browser-vs-desktop)
7. [Voice Commands](#voice-commands)
8. [Settings Panel](#settings-panel)
9. [Connecting Real AI APIs](#connecting-real-ai-apis)
10. [Optional Integrations](#optional-integrations)
11. [Deploy Online](#deploy-online)
12. [Upgrade to Desktop (Electron / Python)](#upgrade-to-desktop-electron--python)
13. [Security Notes](#security-notes)
14. [Limitations](#limitations)
15. [Future Upgrades](#future-upgrades)
16. [Troubleshooting](#troubleshooting)

---

## Quick Start

1. Download or clone this folder.
2. Double-click **`index.html`** (or serve it over **HTTPS**—required for microphone on some hosts).
3. Allow **microphone** and **notifications** when prompted.
4. Open **Settings (⚙️)** → add API keys (optional) → Save.
5. Say the wake word (default: **"jarvis"**) then your command, e.g.  
   *"Jarvis, what time is it?"*

---

## Setup Guide

### Requirements

- Modern Chromium browser (Chrome, Edge, Brave) recommended
- Microphone
- Speakers or headphones
- Internet for cloud AI and weather (offline mode works without keys)

### File structure

```
mobiole ai/
├── index.html    ← Entire app (UI + logic)
└── README.md     ← This guide
```

### First-run checklist

| Step | Action |
|------|--------|
| 1 | Open `index.html` |
| 2 | Click anywhere if audio/music is blocked |
| 3 | Allow microphone access |
| 4 | Toggle 🎤 if listening did not auto-start |
| 5 | Open Settings → set AI name, wake word, voice |
| 6 | Add Gemini or OpenAI key for full AI chat |
| 7 | Add OpenWeatherMap key for live weather |

### Edit defaults in code (optional)

In `index.html`, find the **`CONFIG`** object near the top of the `<script>` block:

```javascript
const CONFIG = {
  defaultOwner: 'Amar Gupta',
  ownerTitle: 'Sir',
  defaultAiName: 'JARVIS',
  defaultWakeWord: 'jarvis',
  geminiApiKey: '',      // ★ Paste key here OR use Settings UI
  openaiApiKey: '',
  weatherApiKey: '',
  aiProvider: 'offline',
};
```

**Prefer the Settings UI** so keys stay in `localStorage` on your machine—not in shared source files.

---

## API Key Instructions

### Google Gemini (recommended)

1. Go to [Google AI Studio API Keys](https://aistudio.google.com/apikey).
2. Create an API key.
3. In JARVIS **Settings** → paste into **Google Gemini API Key**.
4. Set **AI Provider** to **Google Gemini** → Save.

### OpenAI

1. Go to [OpenAI API Keys](https://platform.openai.com/api-keys).
2. Create a key (`sk-...`).
3. Paste in **OpenAI API Key** → set provider to **OpenAI** → Save.

### OpenWeatherMap (weather)

1. Register at [OpenWeatherMap](https://openweathermap.org/api).
2. Copy your API key.
3. Paste in **OpenWeatherMap API Key** → set **Default City** → Save.

### Spotify / YouTube (advanced)

| Service | In-browser today | Full integration |
|---------|------------------|------------------|
| **YouTube** | Opens search/results in new tab | YouTube Data API + OAuth in Electron/backend |
| **Spotify** | Not included (placeholder) | [Spotify Web API](https://developer.spotify.com/) + redirect URI |

Example Spotify flow (future backend):

```javascript
// Placeholder — requires server-side token exchange
const SPOTIFY_CLIENT_ID = 'YOUR_CLIENT_ID';
// Redirect user to Spotify OAuth, store refresh token securely on server
```

---

## Browser Permissions

| Permission | Why | How to enable |
|------------|-----|----------------|
| **Microphone** | Voice commands & waveform | Address bar → site settings → Allow mic |
| **Notifications** | Desktop alerts + notification center | Allow when prompted |
| **Autoplay** | Speech + demo music | Click page once after load |
| **HTTPS** | Mic/API on hosted sites | Deploy with SSL (GitHub Pages, Netlify, etc.) |

---

## Supported Browsers

| Browser | Speech recognition | Speech synthesis | Notes |
|---------|-------------------|------------------|-------|
| **Chrome** | ✅ | ✅ | Best experience |
| **Edge** | ✅ | ✅ | Recommended |
| **Brave** | ✅ | ✅ | Allow mic per site |
| **Safari** | ⚠️ Limited | ✅ | Web Speech quirks |
| **Firefox** | ❌ No continuous SR | ✅ | Use text input |

---

## Features: Browser vs Desktop

Browsers **cannot** control the OS (apps, brightness, system volume) for security reasons.

### Works in browser (now)

- Voice input (continuous) + **voice-only AI replies** (speech synthesis)
- Text command box
- Wake word (say e.g. "jarvis" before command)
- Particle orb + mic waveform visualization
- Open websites, Google search, YouTube search
- Time / date
- Weather (with API key)
- Demo music stream + pause/resume
- In-app + Web Notifications (with permission)
- Local memory, chat history, command history
- Themes, SFX, settings panel
- Offline fallback responses
- Coding/gaming prompts (full quality with cloud API)

### Needs Electron or Python backend

| Feature | Why |
|---------|-----|
| Open local apps / files / folders | OS shell access |
| System brightness | OS APIs |
| System volume | OS audio APIs |
| Read all OS notifications | OS notification APIs |
| Run 24/7 with mic when closed | Background process |
| Auto-start at Windows login | Registry / startup folder |
| Chrome tab control | Browser extension or native bridge |

### Upgrade path

1. **PWA** — Add `manifest.json` + service worker for installable app (still limited when tab closed).
2. **Electron** — Wrap `index.html`; use `nodeIntegration` + `child_process` for `start`, `explorer`, brightness (Windows: `powershell`, macOS: `osascript`).
3. **Python** — Flask/FastAPI backend + `pyttsx3` / `speech_recognition` + `psutil`, `pyautogui`, `win10toast`.

---

## Voice Commands

Examples (say wake word first if continuous mode is on):

| Say | Result |
|-----|--------|
| *Jarvis, what time is it* | Speaks current time |
| *Jarvis, what's the weather* | Weather (needs API key) |
| *Jarvis, search Python tutorials on Google* | Opens Google search |
| *Jarvis, play lofi on YouTube* | Opens YouTube results |
| *Jarvis, play music* | Demo audio stream |
| *Jarvis, pause music* | Pauses audio |
| *Jarvis, volume up* | Assistant voice volume |
| *Jarvis, open github.com* | New tab |
| *Jarvis, remember my birthday is May 16* | Saves to local memory |
| *Jarvis, help me debug this API error* | AI coding help (with API key) |
| *Jarvis, gaming tips* | FPS / performance tips |

---

## Settings Panel

| Setting | Description |
|---------|-------------|
| **AI Name** | Display name (editable; default JARVIS) |
| **Owner Name** | Amar Gupta (customizable) |
| **Wake Word** | Activates listening window |
| **AI Voice** | Browser TTS voice list |
| **Theme** | Cyan, Matrix, Crimson, Gold |
| **Sound effects** | UI bleeps |
| **Continuous listening** | Always-on mic with wake word |
| **Auto-start** | Start listening on page load |
| **API keys** | Gemini, OpenAI, Weather |
| **AI Provider** | Offline / Gemini / OpenAI |

---

## Connecting Real AI APIs

### Gemini (already wired)

Settings → Gemini key → Provider: **Gemini**.  
Uses `gemini-1.5-flash` (change `CONFIG.geminiModel` in code if needed).

### OpenAI (already wired)

Settings → OpenAI key → Provider: **OpenAI**.  
Uses `gpt-4o-mini` by default.

### Custom endpoint

Duplicate the `AI.gemini()` pattern in `index.html` and add a new provider in `handleUserInput` → `AI.chat()`.

---

## Optional Integrations

### Electron shell (minimal example)

```javascript
// main.js (separate Electron project)
const { app, BrowserWindow, ipcMain } = require('electron');
const { exec } = require('child_process');

ipcMain.handle('open-app', (_, name) => {
  exec(`start ${name}`); // Windows
});

// Renderer: window.electronAPI.openApp('notepad')
```

### Python notification reader (sketch)

```python
# pip install win10toast / dbus-python depending on OS
# Expose GET /notifications via FastAPI; JARVIS fetch() from localhost
```

### Notification API (browser)

Already used: `Notification.requestPermission()` + in-app notification center.

---

## Deploy Online

1. Push folder to GitHub.
2. Enable **GitHub Pages** or use **Netlify** / **Vercel**.
3. **Important:** Microphone requires **HTTPS** on public URLs.
4. Do **not** commit API keys—use Settings on each device.

### Local HTTPS (testing)

```bash
npx serve . -l 3000
# Or use ngrok / mkcert for SSL
```

---

## Upgrade to Desktop (Electron / Python)

**Full Hindi/English guide:** [`desktop/DESKTOP-GUIDE.md`](desktop/DESKTOP-GUIDE.md)

### Quick start (Electron — Windows)

```powershell
cd "c:\Users\admin\Desktop\mobiole ai\desktop"
npm install
npm start
```

Same JARVIS UI + system tray (24/7) + open apps + brightness + system volume.

| Goal | Approach |
|------|----------|
| True 24/7 | Electron app in system tray (`desktop/main.js`) |
| Startup on boot | Tray menu or `app.setLoginItemSettings` |
| Open Notepad, VS Code, etc. | Voice: *"Jarvis, open notepad"* |
| Brightness / volume | Electron + PowerShell WMI / `loudness` npm |
| Python alternative | `python desktop/server.py` |

Keep `index.html` as the UI; Electron adds `window.jarvisDesktop` bridge automatically.

---

## Security Notes

- API keys in **localStorage** are visible on your machine—never share your profile/browser data.
- Do not commit keys to Git or screenshot Settings with keys visible.
- Cloud APIs send voice-derived **text** to Google/OpenAI—review their privacy policies.
- Hosted copies over HTTPS still run client-side; keys are not safe on a **public shared** page unless each user enters their own.
- For production, use a **backend proxy** so keys never ship to browsers.

---

## Limitations

1. **No true OS control** in pure HTML.
2. **No mic when tab is closed** (browser policy).
3. **Wake word** is simple text matching—not Porcupine-grade.
4. **Firefox** lacks reliable `SpeechRecognition`.
5. **iOS Safari** has limited background audio/speech.
6. **Music** uses a demo URL; replace in `Device.playMusic()` for your library.
7. **"24/7"** means "while tab is open"; desktop app required otherwise.

---

## Future Upgrades

- [ ] Porcupine / custom wake word engine
- [ ] Service Worker + PWA install
- [ ] Electron tray app + global hotkey
- [ ] Spotify / YouTube Data API
- [ ] Encrypted backend for API keys
- [ ] Multi-language recognition
- [ ] Screen reader / vision assist
- [ ] Home Assistant / smart home bridge

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Mic not working | Allow permission; use HTTPS; try Chrome |
| No voice output | Check volume; click page; pick voice in Settings |
| Recognition stops | Toggle 🎤; check retries in console |
| API errors | Verify key, billing, and provider selection |
| Weather fails | Check city name and OpenWeather key activation delay |
| CORS / API blocked | Normal for some APIs—use backend proxy |
| Auto-listen annoying | Disable continuous listening in Settings |
| Wake word not detected | Speak clearly: "Jarvis, [command]" |

### Console debug

Press **F12** → Console. Look for `Speech error` or `Gemini API error` messages.

---

## Credits

Built for **Amar Gupta**.  
Inspired by cinematic AI assistants.  
Uses Web Speech API, Canvas, and LocalStorage—no frameworks required.

---

**Enjoy your assistant, Sir.**
cd "c:\Users\admin\Desktop\mobiole ai\mobile"
npm install
npx cap add android
npx cap sync android
npx cap open android