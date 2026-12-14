# Use on your phone

Sprigo can run in your phone's browser while your computer does the work. The computer is the server; the phone is the screen, microphone and speaker. The two talk over [Tailscale](https://tailscale.com), a private network between your own devices, so nothing is exposed to the internet.

## Set it up

1. Install Tailscale on the computer and on the phone, and sign in with the same account.
2. On the computer, open **Settings → Privacy & data → Use on your phone** and turn it on. If Tailscale asks you to allow sharing, allow it on the page that opens, then turn the switch on again.
3. Choose **Show the code** and scan it with the phone's camera. Sprigo opens at the computer's Tailscale address.
4. On iPhone, turn silent mode off, or you won't hear the tutor.

Keep the computer on and the app open: the phone has no copy of the data. Sprigo runs on one device at a time. While the phone is connected, the computer says "Continuing on your phone"; **Continue here** takes the session back and reloads the data.

## What runs where

| Thing | Where it runs |
| --- | --- |
| Your data | The computer's database, with the phone reading and writing it through the app |
| API keys | The computer's system keychain |
| Speech recognition | The computer: Whisper, or Deepgram and a custom endpoint with the key kept there |
| AI | The computer: a local Ollama model, or a cloud provider with the computer's key |
| Voices | The phone: the system voice or Piper |

For a cloud provider, the phone only sends the request to the computer. The computer calls the provider's official API host with its key, so the key is never sent to or stored on the phone.

## Limits

- A **custom AI endpoint** (a server address you typed) works on the computer only. The phone can't use it.
- **LM Studio** runs on the computer's own localhost; on the phone Sprigo tells you the model is local to the computer. Use LM Studio on the computer.
- **Kokoro** isn't offered on the phone: it runs out of memory in mobile Safari. The phone has its own voice setting: the system voice or Piper.
- Settings on the phone has no AI tab. Pick the provider, model and voice on the computer.

## Troubleshooting

- **Nothing loads.** Check that Tailscale is signed in on both devices with the same account, then turn the switch off and on again.
- **"No cookie auth credentials found".** The phone tried to call a cloud provider without a key. This was fixed in 1.19.0: the computer now makes the call with its key. Update Sprigo on the computer and reload the page on the phone.
- **No microphone.** Open the phone page at its Tailscale HTTPS address, not a plain local network address; a phone only allows the microphone on a secure page.
- **No sound on iPhone.** Turn off silent mode.
- **The computer took the session back.** "One device at a time" is by design; reopen the page on the phone to continue there.

More in [[Troubleshooting]]. Setting up the model itself is in [[AI Model Setup]]; voices are in [[Voice and Microphone]].
