# Zexit Brand Studio — showcase

> An AI content-automation SaaS for **Arabic-speaking small businesses**. A shop
> owner describes what they want in plain Arabic (by text or voice) and the
> platform **plans the post, writes the Arabic copy, generates on-brand images,
> and publishes straight to Instagram** — including fully autonomous, scheduled
> daily campaigns.

Built by me and a partner. **This is a showcase** — the production source is
private (it's a live product); this repo explains what it does, how it's built,
and the parts most relevant to practical AI-automation work, with real
screenshots.

---

## What it is (and who it's for)

Most Arab small businesses — a bakery, a barber, a small clothing brand — can't
afford a marketing team or an agency. Zexit is the marketing team: the entire
product **and every piece of content it produces is in Arabic**, driven by a
chat/voice interface, so a non-technical owner can run a real Instagram content
operation by just talking to it.

---

## See it in action — a real session

I asked the agent (in Arabic) for a short carousel about a trip to Rome. Instead
of blindly generating, it **has a conversation first** — it suggested landmarks,
then asked the **marketing goal** (bookings vs. brand awareness) before spending
anything:

![agent conversation](./images/live-1-agent-reply.png)

Then it **generated a real, on-brand image of the Colosseum with an Arabic
caption** — with per-image tools (regenerate, edit, use-as-reference, save):

![live generation](./images/live-3-generated-live.png)

## Onboarding — a voice-driven, 16-step brand interview

The owner sets up their brand by talking to it, in Arabic (RTL). Every step is
the same cinematic orb interface:

![voice onboarding](./images/fresh-5-voice-onboarding.png)
![audience step](./images/onboard-4-audience.png)

## More features

**Autonomous daily campaign** — a saved workflow that picks a new destination
each day and auto-generates + publishes a carousel, 7 stories, and a reel across
a 3-hour window:

![automation](./images/fresh-6-automated-campaign.png)

**It plans before it generates** — full content plan (10-slide carousel + 7
stories with transitions + reel) worked out in chat:

![content plan](./images/fresh-9-content-plan.png)

**Character-consistent asset library** — the same person rendered across every scene/format:

![gallery](./images/fresh-7-gallery-consistency.png)

**Multi-tenant** — one account manages several separate brands, each with its own
knowledge, assets, and theme:

![multi-tenant](./images/live-5-multitenant-accounts.png)

<details>
<summary>More screenshots</summary>

![chat to content](./images/fresh-1-generated-content.png)
![welcome](./images/fresh-4-welcome-blackhole.png)
![brand kit](./images/fresh-2-studio-brandkit.png)
![command palette](./images/fresh-8-command-palette.png)
![orb](./images/fresh-3-orb.png)

</details>

---

## How it works (the AI pipeline)

```
User (Arabic text/voice)
      │
      ▼
Claude "brain"  ── plans the content in a 3-phase workflow, reads a tiered
      │            brand-knowledge base (voice, audience, colors, past posts)
      ▼
Arabic copywriter (LLM)  ── captions written in the brand's real voice,
      │                     learned from the account's previous captions
      ▼
Image generation (fal.ai)  ── brand-locked, character-consistent images via
      │                        reference images + engineered prompts
      ▼
Supabase Storage  ── re-hosts assets to permanent URLs
      │
      ▼
Meta Graph API  ── publishes carousel / stories / reels to Instagram
      │
      ▼
Usage ledger  ── every AI call + cost is logged
```

A **cron scheduler** runs the whole pipeline autonomously on a recurring
schedule (the "daily campaign" above), with pause / edit / run-now controls.

---

## Tech stack

| Layer | Tech |
|---|---|
| App | Next.js 16 (App Router), React 19, TypeScript, Tailwind |
| AI orchestration | Vercel AI SDK, OpenRouter (Claude + Gemini) |
| Image/Video gen | fal.ai |
| Data / auth / storage | Supabase (Postgres + **pgvector** + Storage + Auth) |
| Publishing | Meta Graph API (Instagram) |
| Voice | Speech-to-text + text-to-speech routes (voice onboarding & input) |
| Scheduling | Cron-driven autonomous campaigns |

---

## Why this is relevant to a practical AI-automation role

This project is basically a marketing **AI-automation** system, and the day-to-day
work of building it maps directly onto that kind of role:

- **Building practical AI workflows, not research** — the core value is a
  multi-step pipeline (plan → copy → image → publish) that does a real job, end
  to end, autonomously.
- **Prompt & instruction engineering** — most of the quality lives in the
  prompts: a tiered brand-knowledge system the model reads before acting,
  reference-image prompting for character consistency, and image prompts tuned
  with photographic controls (film-stock color grades, depth layers,
  phone-shot vs. editorial styles).
- **Turning repeated tasks into automations** — a one-off "make me a post"
  becomes a scheduled, hands-off daily campaign via the cron scheduler.
- **API / tool integration** — wiring together several external services
  (OpenRouter, fal.ai, Supabase, Meta Graph API) into one reliable flow.
- **Reviewing & improving AI output** — brand-locking, a regenerate/edit loop,
  and caption-style learning to keep outputs on-voice and human-sounding.
- **Documenting cost & behavior** — a usage ledger records every AI call and its
  cost, so the system is observable and debuggable.

I work with **Claude and ChatGPT daily** and build with AI coding tools.

---

*Screenshots are from the live product (a partner's demo brand account). Source
code is kept private. Happy to give a live walkthrough.*
