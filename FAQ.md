# FAQ

**Is Sprigo free?**
Yes. It's open source under the MIT license, with no account, subscription or ads. A cloud AI provider, if you choose one, bills you directly.

**Does it work offline?**
Yes, with a local model (Ollama or LM Studio), Whisper and a local voice. Only downloads (model, voices, updates) need the internet.

**Where is my data?**
In a local SQLite database in the app data folder, with daily backups:

- macOS: `~/Library/Application Support/com.ozerozdas.sprigo`
- Windows: `%APPDATA%\com.ozerozdas.sprigo`
- Linux: `~/.local/share/com.ozerozdas.sprigo`

You can move it (for example to a synced folder), export it or import it in Settings.

**What does Sprigo send?**
Only what you send. **Feedback** goes when you press **Send**: the text you write plus the app version, platform and language, and nothing that identifies you. There is also an anonymous survey check, on by default: when you open the Learn screen, Sprigo may ask one short question and show it there. Only your answer (and an optional comment), the app version, platform and language go with it. Turn it off in **Settings → Privacy & data → Check for surveys**. API keys stay in the system keychain, and audio is never stored.

**Can I use it on two computers?**
Put the data folder in a synced folder. A lock file makes sure only one device writes at a time.

**Which languages can I learn?**
English, Spanish, French, German, Turkish and Hungarian from A1 to C2, Dutch from A1 to C1, and starter A1 courses in Italian, Portuguese, Romanian and Persian. More are on the way, and you can help: [[Writing a Course]].

**Which interface languages are there?**
English, Turkish, German, French, Spanish, Hungarian, Russian, Italian and Portuguese. A new one is a single JSON file ([good first issue](https://github.com/ozerozdas/sprigo/issues/9)).

**Can I learn through my own language?**
Yes. Pick your native language in **Settings → Profile** (or when you create a profile); translations and explanations come in it. If your language reads right to left, such as Persian or Arabic, that text is drawn right to left since 1.19.1.

**Why are the lessons weak or wrong sometimes?**
Usually because the model is small. Use 4B or larger: [[AI Model Setup]]. The AI settings show how tested models scored in Sprigo's own lesson measurements. If a specific exercise is wrong, you can appeal it in the lesson.

**Does Sprigo listen all the time?**
No. The microphone is only on during speaking exercises and live lessons, and audio is never stored.

**Can I use it on my phone?**
Yes, through [Tailscale](https://tailscale.com): turn on **Settings → Privacy & data → Use on your phone** on the computer and scan the code. Data, keys, speech recognition and the AI all run on the computer, which must be on. See [[Use on your phone]].

**How do I report a bug or suggest a feature?**
Bugs: [open an issue](https://github.com/ozerozdas/sprigo/issues/new/choose). Ideas: [Ideas & Feature Requests](https://github.com/ozerozdas/sprigo/discussions/categories/ideas-feature-requests).
