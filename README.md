<p align="center">
  <img src="assets/banner.svg" alt="Hermes Social Media Skills" width="100%"/>
</p>

<p align="center">
  <strong>AI-powered Chinese social media content pipeline for Hermes Agent.</strong><br>
  Voice modeling → topic ideation → post writing → multi-platform distribution.
</p>

<p align="center">
  <a href="#skills"><strong>Skills</strong></a> ·
  <a href="#installation"><strong>Install</strong></a> ·
  <a href="#usage"><strong>Usage</strong></a> ·
  <a href="#how-it-works"><strong>How It Works</strong></a> ·
  <a href="https://clawhub.ai"><strong>Marketplace</strong></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Hermes%20Agent-v0.11%2B-blue?style=flat-square" alt="Hermes v0.11+">
  <img src="https://img.shields.io/badge/license-MIT-green?style=flat-square" alt="MIT License">
  <img src="https://img.shields.io/badge/skills-4-orange?style=flat-square" alt="4 Skills">
  <img src="https://img.shields.io/badge/language-Chinese%20%7C%20English-red?style=flat-square" alt="Chinese/English">
</p>

---

## Why This Exists

Writing consistent, high-quality social media content at scale is hard. Most AI writing tools produce generic, soulless text that sounds like ChatGPT wrote it. And even when you get a good post, adapting it for different platforms (WeChat vs Xiaohongshu vs LinkedIn) means rewriting from scratch.

These skills solve that. They give Hermes Agent the specialized knowledge to:

- **Learn your unique voice** from your actual writing samples
- **Generate 30+ topic ideas** in one session using a pillar × format matrix
- **Write posts that don't sound like AI** — with built-in "AI-speak" removal for Chinese
- **Adapt one piece of content to 5 platforms** — each in its native format and tone

Built for the Chinese social media ecosystem: WeChat Official Accounts, Xiaohongshu (RED), LinkedIn, Twitter/X, Zhihu, and WeChat Moments.

## Skills

| # | Skill | What It Does | Trigger |
|---|-------|-------------|---------|
| 1 | [`voice-builder`](skills/voice-builder/) | Builds a personal voice profile from interview + writing samples | "build my voice", "学习我的写作风格" |
| 2 | [`content-ideation`](skills/content-ideation/) | Generates 30+ post ideas via pillar × format matrix | "想选题", "what should I post" |
| 3 | [`social-post-writer`](skills/social-post-writer/) | Writes full posts with hooks, 5 structural frameworks, and AI-speak removal | "写帖子", "draft a post" |
| 4 | [`platform-adapter`](skills/platform-adapter/) | Adapts one source post into 5 platform-native versions | "分发", "repurpose to all platforms" |

Each skill works standalone. Chained together, they form a **content factory pipeline**.

## Installation

### From the Skill Marketplace (recommended)

```bash
hermes skills install voice-builder
hermes skills install content-ideation
hermes skills install social-post-writer
hermes skills install platform-adapter
```

### From GitHub

```bash
hermes skills tap add ewkeee/hermes-social-skills
hermes skills install voice-builder
# repeat for: content-ideation, social-post-writer, platform-adapter
```

### Manual

```bash
git clone https://github.com/ewkeee/hermes-social-skills.git
cp -r hermes-social-skills/skills/* ~/.hermes/skills/social-media/
```

## Usage

### Quick Start

```bash
# 1. Build your voice profile (do this first — everything else depends on it)
hermes -s voice-builder

# 2. Generate this week's content ideas
hermes -s content-ideation "给我这周的选题"

# 3. Write a post from one of the ideas
hermes -s voice-builder -s social-post-writer "把选题3写成公众号文章"

# 4. Adapt to all platforms
hermes -s voice-builder -s platform-adapter "把这篇文章分发到各平台"
```

### Voice Profile (Required)

Run `voice-builder` **first**. It creates a `voice-profile.md` saved to your OrbitOS vault. Every other skill reads this file before writing — this is how output stays consistent in your voice, not generic AI-speak.

## How It Works

```
┌─────────────────────────────────────────────────────────┐
│                    voice-builder                        │
│               about-me + voice-profile                  │
│            (read by every skill below)                  │
└────────────────────────┬────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────┐
│                  content-ideation                       │
│              4 pillars × 8 formats                      │
│           = 32+ post ideas per session                  │
└────────────────────────┬────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────┐
│                 social-post-writer                      │
│    6 hook strategies · 5 frameworks (PAS/AIDA/BAB/      │
│    STAR/SLAY) · AI-speak blacklist for Chinese          │
└────────────────────────┬────────────────────────────────┘
                         │
         ┌───────────────┼───────────────┐
         ▼               ▼               ▼
┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│   WeChat    │ │ Xiaohongshu │ │  LinkedIn   │
│  Official   │ │    (RED)    │ │             │
│   Account   │ │             │ │             │
└─────────────┘ └─────────────┘ └─────────────┘
         │               │               │
         └───────────────┼───────────────┘
                         ▼
┌─────────────────────────────────────────────────────────┐
│                  platform-adapter                       │
│        One source → 5 platform-native versions          │
│     + publishing schedule with optimal time slots       │
└─────────────────────────────────────────────────────────┘
```

## Platform Coverage

| Platform | Format | Tone | Max Length | Hashtags |
|----------|--------|------|------------|----------|
| WeChat Official Account | Long-form article | Semi-formal | Unlimited | No |
| Xiaohongshu (RED) | Emoji-broken lines | Friendly, useful | 500-800 chars | 5-10 |
| LinkedIn | Bilingual, spaced | Professional, approachable | 800-1200 chars | 3-5 |
| Twitter/X | Thread (1/N) | Tight, punchy | 200/tweet | 0-2 |
| WeChat Moments | Casual share | Relaxed, real | <300 chars | No |
| Zhihu | Structured answer | Expert, data-backed | 1000+ chars | No |

### Optional Hermes Tweet Route for Twitter/X

The Twitter/X version generated by `platform-adapter` remains a draft until the
user approves it. [Hermes Tweet](https://github.com/Xquik-dev/hermes-tweet) can
add an optional X workflow to Hermes Agent:

```bash
hermes plugins install Xquik-dev/hermes-tweet --enable
```

Use `tweet_explore` to find a supported route, then use `tweet_read` for
read-only research such as X search, trends, profiles, or replies. Keep action
endpoints disabled for drafting and unattended sessions. Enable
`HERMES_TWEET_ENABLE_ACTIONS=true` only for a session with an explicit approval
step, then use `tweet_action` for the approved post, reply, DM, or account
action.

Xquik is an independent third-party service. Not affiliated with X Corp.
"Twitter" and "X" are trademarks of X Corp.

## What Makes These Different

1. **Voice-first architecture.** Every skill reads `voice-profile.md` before writing. No more "sounds like ChatGPT."

2. **AI-speak removal for Chinese.** Built-in blacklist kills generic AI phrases: "综上所述" (in summary), "值得注意的是" (it's worth noting), "在当今时代" (in today's era), and 15+ others. Replaced with natural colloquial alternatives.

3. **Platform-native adaptation.** Not copy-paste with different hashtags. Xiaohongshu gets emoji-broken friendly lines. LinkedIn gets bilingual professional hooks. WeChat Moments gets casual, under-300-char snippets. Each platform has its own language.

4. **Production-tested frameworks.** PAS, AIDA, BAB, STAR, SLAY — 5 battle-tested post structures with clear guidance on when to use each.

5. **Integrated with Hermes Agent.** Native skill format, auto-loads dependencies, saves output to your Obsidian vault.

## Requirements

- **Hermes Agent** v0.11+
- **OrbitOS vault** or Obsidian (for storing voice profiles and output)
- Python 3.10+ (for the agent runtime)

No API keys needed for core functionality. Some skills use public APIs for research (ipwho.is, social media profile lookups).

## Contributing

Found a way to improve a skill? [Open a PR](https://github.com/ewkeee/hermes-social-skills/pulls). Got a new skill idea? [Open an issue](https://github.com/ewkeee/hermes-social-skills/issues).

Skills follow the [Hermes Agent skill specification](https://hermes-agent.nousresearch.com/docs). Each skill is a single `SKILL.md` with YAML frontmatter.

## Credits

Architecture inspired by [Charlie Hills' social-media-skills](https://github.com/charlie947/social-media-skills) — adapted and localized for the Chinese social media ecosystem and the Hermes Agent platform.

## License

MIT — use these however you like. If they help you grow, a star on the repo is appreciated ⭐

---

<p align="center">
  <sub>Built by <a href="https://github.com/ewkeee">Dex Digital Factory</a> · <a href="https://clawhub.ai">Available on ClawHub</a></sub>
</p>
