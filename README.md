# Minimum Viable Context (MVC)

A Claude Code skill that builds a deep context document for your company, product, or brand through automated research + adaptive interviewing.

```
 ███╗   ███╗██╗   ██╗ ██████╗
 ████╗ ████║██║   ██║██╔════╝
 ██╔████╔██║██║   ██║██║
 ██║╚██╔╝██║╚██╗ ██╔╝██║
 ██║ ╚═╝ ██║ ╚████╔╝ ╚██████╗
 ╚═╝     ╚═╝  ╚═══╝   ╚═════╝
 Minimum Viable Context
 by Alejo Escriva
```

## What It Does

Most people open ChatGPT or Claude and start prompting from zero. No context. No background. The output sounds like it was written for nobody in particular. Because it was.

MVC fixes this. Give it your website URL and it will:

1. **Scrape your website** -- homepage, about, pricing, features, blog, testimonials
2. **Research your social profiles** -- Twitter/X, LinkedIn, Instagram
3. **Show you what it learned** -- organized by 10 context categories
4. **Ask targeted questions** -- only about what the research couldn't find (goals, ICP depth, competitive intel, voice preferences)
5. **Generate a structured context file** -- `[product-name]-minimum-viable-context.md`

Drop that file into any AI conversation and it immediately understands your business at a deep level.

## Install

```bash
npx skills add alejoras/minimum-viable-context@mvc -g -y
```

## Usage

In Claude Code, run:

```
/mvc
```

Or just say "minimum viable context" or "set up context for my company."

## How It Works

The skill tracks confidence across 10 weighted categories:

| Category | Weight |
|----------|--------|
| Core Identity | 15% |
| Target Audience | 15% |
| Voice & Tone | 12% |
| Goals & Priorities | 12% |
| Competitive Landscape | 10% |
| Product & Pricing | 10% |
| Digital Presence | 7% |
| Traction & Proof | 7% |
| Content & Messaging | 7% |
| Business Context | 5% |

It keeps asking until it hits 95%+ overall confidence. Max 3 questions per round. Progress bars shown every round so you always see momentum.

## The Principle

> "If I had an hour to chop down a tree, I'd spend 50 minutes sharpening the axe."

Same principle applies to AI. The more context you feed, the less editing you do on the other end. Same tools. Wildly different results. The difference is context.

## Author

Built by [Alejo Escriva](https://www.linkedin.com/in/alejoescriva/)
