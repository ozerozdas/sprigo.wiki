# Troubleshooting

Before you ask for help, check your version in **Settings → Profile** next to **Check**, and update if a new one is available.

## Installing

**macOS says the app is damaged or can't be opened.**
The app isn't notarized yet. Run `xattr -dr com.apple.quarantine /Applications/Sprigo.app` once. See [[Installation]].

## AI

**"No local model found"**
Ollama isn't running, or isn't on `http://localhost:11434`. Start the Ollama app, then check again in **Settings → AI & voice → AI provider**.

**"Ollama is running but has no models yet"**
Let Sprigo download the suggested model, or run `ollama pull qwen3.5:4b`.

**"Could not connect"**
- LM Studio: the local server must be started and a model loaded.
- Cloud: check the API key and your account's credit.
- A custom address: check the port and that nothing (VPN, firewall) blocks localhost.

**"Lesson could not be generated"**
The model returned something Sprigo couldn't use. Try again; if it keeps happening, use a model of 4B or more — the settings show which models did well in Sprigo's measurements. Some small models also fail to produce structured JSON reliably.

**The tutor is slow to reply.**
The first reply loads the model into memory. After that, speed depends on model size and hardware. A smaller model, or a GPU, helps. Close other heavy apps to free memory.

## Voice

**Sprigo doesn't hear me.**
- Check the microphone permission (see [[Voice and Microphone]]).
- Make sure **Settings → Speaking exercises** is on.
- Use **Try it** in the speech settings to test your microphone.

**"No microphone access"**
Allow Sprigo in your OS microphone settings, then restart the app.

**The tutor stops talking by itself.**
The microphone hears the speakers and treats it as you cutting in. Use headphones, or turn off **Cut in on the tutor**.

**In hands-free mode the tutor reacts to its own voice.**
The microphone is hearing your speakers. Use headphones. Sprigo ignores speech that starts while the tutor is talking, but a loud speaker can still get through and be taken as a command or an answer.

**"Local voice unavailable, switched to the system voice"**
Piper or Kokoro couldn't run, for example because the voice download failed or the language isn't supported (Kokoro is English only). Pick the voice again in Settings, or keep the system voice.

**No sound on iPhone.**
Turn off silent mode.

## On the phone

**"No cookie auth credentials found".**
The phone tried to call a cloud AI provider itself, without a key. This was fixed in 1.19.0: the computer makes the call with its key. Update Sprigo on the computer and reload the page on the phone.

**A custom AI endpoint or LM Studio doesn't work on the phone.**
That is by design: a custom endpoint is used on the computer only, and LM Studio runs on the computer's own localhost. Use the computer for those. See [[Use on your phone]].

**The phone page won't open.**
Tailscale must be signed in on both devices with the same account, and sharing must be allowed. Turn the switch off and on again.

## Data

**"This data is from a newer version"**
The data folder was last opened by a newer Sprigo, maybe on another device. Update this one.

**I want my old progress back.**
Daily backups are kept in the `backups` folder inside the data folder. Use **Import** in the data settings to restore one.

## Still stuck?

Ask in [Q&A](https://github.com/ozerozdas/sprigo/discussions/categories/q-a-help), or [open a bug report](https://github.com/ozerozdas/sprigo/issues/new?template=bug.yml) with your version, OS, AI provider and model.

For a bug that is hard to describe, turn on **Developer mode**: tap the version in **Settings → Profile** seven times, then use the switch that appears. It writes local logs to the data folder — one per tutor call or chat, plus a daily app log — and nothing is sent anywhere. No audio is written, and API keys and token-shaped strings are redacted. The logs are deleted after 14 days.
