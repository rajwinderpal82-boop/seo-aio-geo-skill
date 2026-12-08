# SEO + AIO + GEO skill for Claude

A free Claude skill that helps **beginners and advanced users** get a website found, just by chatting with Claude.

- **New to SEO?** Claude explains everything in plain words, one click at a time.
- **Experienced?** Say so and Claude goes deeper and faster: crawl and log file analysis, rendering checks, entity and schema graphs, topical authority, content decay, BigQuery and Looker Studio, and AI citation tracking across ChatGPT, Perplexity, Gemini and more.

| Term | Stands for | Main target |
|---|---|---|
| **SEO** | Search Engine Optimization | Classic ranked blue links in Google and Bing |
| **AIO** | AI Optimization / Google AI Overviews | AI-driven search, like Google's AI Overviews and AI Mode |
| **GEO** | Generative Engine Optimization | Being cited in answers from ChatGPT, Perplexity, Gemini, Claude, Copilot |

It helps you:
- **Set up tracking**: Google Search Console, Google Analytics 4, Google Tag Manager, Bing Webmaster Tools, Google Business Profile
- **Check your site's health** and get the top 5 fixes, ranked by impact
- **Write pages that rank and get quoted by AI**, plus schema markup, AI crawler settings and llms.txt (with honest advice on what helps)
- **Earn backlinks the honest way**, with outreach emails written for you
- **Get a simple monthly report** in plain language, with up to 3 next steps

**Safe by default:** Claude shows you exactly what it will change and waits for your "yes" before touching your live site. Risky changes (robots.txt, noindex, redirects, DNS) get an extra warning. It never buys links or uses spam tactics.

---

## Get started in 3 steps

### Step 1: Download the skill

On this page, click the green **Code** button, then **Download ZIP**, and unzip it.
Inside, find the folder `skills/seo-aio-geo`. Zip **that folder** on its own (right-click > Compress / Send to > Compressed folder). You now have `seo-aio-geo.zip`.

### Step 2: Add the skill to Claude

**On claude.ai or the Claude desktop app**
1. Make sure file creation is on: **Settings > Capabilities > "Code execution and file creation"** (or "Create and edit files").
2. Go to **Customize > Skills** ([claude.ai/customize/skills](https://claude.ai/customize/skills)).
3. Click **+**, then **Create skill**, then **Upload a skill**.
4. Choose `seo-aio-geo.zip`. Make sure the skill is switched on.

Skills work on Free, Pro, Max, Team and Enterprise plans. On Team or Enterprise, your admin may need to allow custom skills.

**In Claude Code** (no zip needed)
```
/plugin marketplace add rajwinderpal82-boop/seo-aio-geo-skill
/plugin install seo-aio-geo@seo-aio-geo-skill
```

### Step 3: Let Claude see your site (optional, but recommended)

- Turn on **web search** in Claude so it can read your website, check your robots.txt and sitemap, and research competitors.
- If you use a website or hosting connector (for example WordPress, Shopify, Wix or Hostinger), add it in **Customize > Connectors**. Claude reads first and asks before every change.

Without any connector, the skill still works: Claude guides you through Search Console, Analytics and your website builder one click at a time.

---

## Try saying

- "Check my website www.mybakery.com and tell me the top 5 things to fix."
- "Help me set up Google Analytics and Search Console for my site."
- "How do I show up in ChatGPT and Google AI Overviews for 'best dentist in my city'?"
- "Write a services page for my plumbing business that can rank."
- "Find honest ways to get backlinks for my local shop."
- "Give me my monthly SEO report."
- "I'm an SEO. Here's my crawl export and 60 days of logs: find crawl waste and what AI bots are hitting."
- "Build a 100-prompt panel to track our citations in AI answers against 3 competitors."

## Safety

Claude never changes your live website without showing you the change and getting your "yes". It never buys links, writes fake reviews or uses tricks that break Google's rules. SEO takes time, usually a few months, and nobody can guarantee rankings, so Claude won't promise them either.

## License

MIT. Free to use, share and change.
