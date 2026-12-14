# AI model setup

Sprigo doesn't ship a language model. Lessons, stories and the tutor are written by a model you choose. Until one is set up, lessons are locked.

You can change the provider any time in **Settings → AI & voice → AI provider**. **Test connection** checks it and lists the available models. The same settings show what each tested model scored in Sprigo's lesson measurements: how long its first sentence took, how many exercises passed, and on what hardware. Models under 4B get a warning, because they often write lessons with wrong answers.

## Ollama (recommended)

1. Install [Ollama](https://ollama.com/download) and start it.
2. Open Sprigo. It finds Ollama at `http://localhost:11434`.
3. If no model is installed yet, Sprigo offers to download `qwen3.5:4b` (about 3.3 GB). It runs on your computer, free and offline.

Prefer a model of **4B parameters or more**. Smaller models run, but they write noticeably weaker lessons and sometimes wrong answers, so Sprigo warns when you pick one.

To pull a model yourself:

```bash
ollama pull qwen3.5:4b
```

## LM Studio

1. Install [LM Studio](https://lmstudio.ai) and download a model.
2. Start its local server (default `http://localhost:1234`) and load the model.
3. In Sprigo, choose **LM Studio** as the provider.

## Cloud providers

If your computer can't run a local model well, use a cloud API with your own key:

| Provider | Notes |
| --- | --- |
| OpenAI | Needs an API key. |
| Anthropic | Needs an API key. |
| Gemini | Needs an API key. |
| OpenRouter | One key for many models. |

Keys are stored in the system keychain (macOS Keychain, Windows Credential Manager, Secret Service on Linux), never in Sprigo's database. With a cloud provider, the lesson prompts and your chat messages go to that provider.

## Hardware

A rough guide for local models:

| Model size | Memory | Experience |
| --- | --- | --- |
| under 4B | 8 GB | Sprigo warns; often weak |
| 4B (the suggested size) | 8 GB | A good starting point |
| 8B and up | 16 GB, or a GPU with enough VRAM | Better lessons, slower replies |

On Apple silicon, Ollama uses the GPU automatically. Lessons are generated once and cached, so a slower model mostly affects the first visit to a step and the live tutor's reply time.

## Phone

On your phone (turned on from the computer under **Settings → Privacy & data → Use on your phone**), the computer does the AI work. A local Ollama model answers from the computer.

A cloud provider works on the phone too, through the computer: the computer adds its key and calls only the provider's official API host, so the key never reaches the phone. Two things stay on the computer: a custom AI endpoint (the phone can't use it) and LM Studio, which runs on the computer's own localhost.

See [[Use on your phone]] for setup and limits. Having trouble? See [[Troubleshooting]].
