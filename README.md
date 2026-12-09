# TERM-AI

Tiny terminal AI (Ubuntu + Python 3, no pip installs).

## Setup (once per machine)
```bash
git clone https://github.com/bhavesh-belhekar/TERM-AI.git
cd TERM-AI
chmod +x ai
./ai "hi"   # prompts for API key once and saves it to .key
```

You can also set it via env or file manually:
```bash
export AI_API_KEY="your-key"   # or: echo "your-key" > .key
```

## Use
```bash
./ai "your question"      # one-shot
./ai                      # interactive chat (exit to quit)
```

Notes:
- `.key` is gitignored (never pushed).
- Change `API_URL`/`MODEL` in `ai` for other OpenAI-compatible providers.
