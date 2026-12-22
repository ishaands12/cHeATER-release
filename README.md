# cHeATER

**You mash the keyboard. It types the answer.**

cHeATER is a Mac overlay that reads the question on your screen and writes the answer. In Hacker Mode, every key you press, whatever it is, becomes the next characters of the real solution.

It installs as **Chicken Simulator**.

## Download

**[Download the latest release](../../releases/latest)** (macOS, Apple Silicon)

1. Open the `.dmg` and drag **Chicken Simulator** into Applications.
2. The app isn't signed with an Apple developer certificate, so the first launch needs one extra step: right-click the app, choose **Open**, then **Open** again. If macOS still refuses, run this once in Terminal:
   ```
   xattr -cr "/Applications/Chicken Simulator.app"
   ```
3. Grant the Accessibility and Screen Recording permissions it asks for. Hacker Mode needs Accessibility to type for you.

## How it works

| Shortcut | What it does |
|---|---|
| `⌥C` | **Hacker Mode.** Highlight a question, press `⌥C`, then type anything. Each keystroke types 2 characters of the answer. |
| `⌘H` | Screenshot the problem into the overlay |
| `⌘↵` | Solve |
| `⌘B` | Show / hide the overlay |
| `⌘R` | Start over |
| `⌥P` | Panic: the app quits and a decoy tab opens |

Turn Hacker Mode on in **Settings → Option+C Mode**.

## Models

Pick one in Settings. Bring your own API key, or run fully local.

- Ollama (local, no key)
- Google Gemini
- Azure OpenAI
- Mega LLM
- Inception
- Perplexity

## Disclaimer

Made for fun. No responsibility for use case. You are responsible for how and where you use it.
