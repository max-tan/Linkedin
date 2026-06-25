# LinkedIn Post Generator - Open Source

A free, open-source tool to convert GitHub commits into engaging LinkedIn posts powered by Claude AI.

## Features

- Generate 3 different LinkedIn post variations from GitHub commits
- Choose your tone (Professional, Casual, Thought Leader, Humorous)
- Add/remove emojis and hashtags
- Refine posts with AI feedback
- Get image suggestions for each post
- Learn your writing preferences over time
- 100% client-side - your API key never leaves your browser

## Privacy & Security

This tool is completely open source and runs entirely in your browser:

- No backend server
- Your API key is stored only in your browser's localStorage
- API calls go directly from your browser to Claude
- We never see or store your API key
- View the source code in `index.html`

## How to Use

### Option 1: Online (Easiest)
Visit the live version: **https://maxwelltan.com/tools/linkedin-generator**

This is the easiest way to get started - just open the link and start generating posts!

### Option 2: Local (Self-Hosted)
1. Download `index.html`
2. Open in your browser
3. That's it!

## Getting Your Claude API Key

1. Go to https://console.anthropic.com
2. Sign in or create a free account
3. Navigate to API Keys
4. Click Create Key
5. Copy the key (starts with `sk-ant-`)
6. Paste it in the tool

Free tier includes:
- 5 USD per month in free credits
- Plenty for testing and light use

## How It Works

1. Enter your API key (stored locally, never sent to us)
2. Paste GitHub commits you want to convert
3. Choose your tone and options
4. Click Generate - Claude creates 3 variations
5. Refine posts with feedback
6. Get image suggestions to go with each post
7. Copy and paste to LinkedIn

## Model Used

- Claude Haiku 4.5 - Fast, cheap, perfect for this task
- ~99% cheaper than larger models
- ~$0.80 per million tokens

## Advanced Usage

### Change Claude Model

Edit line 2 in the `<script>` section:
```javascript
const CLAUDE_MODEL = 'claude-haiku-4-5';  // Change this
```

Options:
- `claude-opus-4-6` - Slowest, most expensive, highest quality
- `claude-sonnet-4-6` - Balanced
- `claude-haiku-4-5` - Fastest, cheapest

### Self-Host on GitHub Pages

1. Fork this repository
2. Enable GitHub Pages in settings
3. Point to the `main` branch
4. Visit your fork's GitHub Pages URL

## License

MIT License - See LICENSE file

## Contributing

Found a bug or have a suggestion? Open an issue or submit a pull request!

## FAQ

**Q: Is my API key secure?**
A: Yes! Your API key is stored only in your browser's localStorage and never sent to any server except Claude's API.

**Q: Can I use this offline?**
A: No, it needs to connect to Claude's API. But you can download and host it anywhere.

**Q: How much does it cost?**
A: Only what you use from Claude. Haiku is very cheap - about $0.80 per million tokens.

**Q: Can I self-host this?**
A: Yes! It's a single HTML file. Just save it and open in your browser, or host on any static web server.

**Q: What data is stored?**
A: Only your preferences (in browser localStorage). No posts, commits, or data is ever sent to us.

## Links

- Claude AI: https://claude.ai
- Anthropic: https://anthropic.com
- Source Code: View in `index.html`

---

Made by Maxwell Tan

Open source, trustworthy, and always free.
