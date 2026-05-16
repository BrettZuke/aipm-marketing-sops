# AIPM Marketing & Sales SOPs

Battle-tested marketing and sales doctrine for AIPM students. Drop the skill into Claude Code and your Claude becomes a marketing operator that follows real frameworks instead of generic AI advice.

Pairs with [`aipm-client-research`](https://github.com/BrettZuke/aipm-client-research) — research the client first, then execute with these SOPs.

---

## What's inside

### `frameworks/` — the doctrine

| File | What it covers |
|---|---|
| `vsl_sop.md` | How to write a Video Sales Letter that converts |
| `webinar_funnel_sop.md` | End-to-end webinar funnel architecture |
| `webinar_presentation_sop.md` | Slide-by-slide presentation structure for 60-90 min webinars |
| `webinarjam_setup_guide.md` | Practical setup guide for WebinarJam |
| `copywriting_frameworks.md` | Copy Elite's 8 modules (Specific Conditions, Text-Subtext, Pain-Confidence, etc.) |
| `interactive_lead_magnet_sop.md` | 4-prompt sequence to build a Lovable/Bolt interactive lead magnet |
| `manychat_follow_gate.md` | 3x follow-gate ManyChat flow — turns lead magnets into follower growth |

### `case-studies/` — live examples

- `scott_kelly_webinar_sop.md` — full 90-slide breakdown of a high-converting webinar
- `scott_kelly_webinar_design.md` — visual design system extracted from the same webinar
- `shelby_sapp_webinar_sop.md` — Shelby Sapp webinar structural breakdown

### `skills/` — Claude Code integration

- `marketing-sop/SKILL.md` — `/marketing-sop` command routes any marketing task to the right framework

### `sales/` — coming soon

Jeremy Miner (NEPQ) and Stecko frameworks in progress. See `sales/README.md`.

---

## Setup (2 commands)

```bash
git clone https://github.com/BrettZuke/aipm-marketing-sops.git
cp -r aipm-marketing-sops/skills/* ~/.claude/skills/
```

Restart Claude Code. Done.

---

## Usage

In Claude Code, type:

```
/marketing-sop
```

Claude will ask what you're trying to do (write a VSL, design a webinar, build a lead magnet, audit copy, etc.), pull the right framework from `frameworks/`, ask for the inputs it needs (your offer, your avatar, your current funnel), and produce the output following the framework exactly.

You can also read any framework directly — they're plain markdown.

---

## Recommended workflow

1. **Research the client** — use `/client-dossier @handle` from [aipm-client-research](https://github.com/BrettZuke/aipm-client-research) to get a 13-section dossier on your client.
2. **Pick the marketing task** — VSL, webinar, lead magnet, ad copy, etc.
3. **Run `/marketing-sop`** — Claude reads the framework + uses the dossier as the avatar context, then produces the output.
4. **Iterate against the framework** — every revision should cite which framework principle it's improving.

---

## Why this exists

Generic AI marketing advice is everywhere. Most of it is wrong, surface-level, or built by people who've never sold anything. This repo is the opposite: every framework here is one we've used to ship offers, and we know what works because we have the funnel data behind it.

Use it. Pressure-test it. Ship things.

---

## Contributing

If you're an AIPM student and you've adapted one of these for a specific niche or built on top, open a PR — that's how the doctrine compounds.

Two rules:
1. **Don't republish other people's IP verbatim.** Reference Jeremy Miner's NEPQ; don't paste his course content. Structure > quoted material.
2. **Strip client-specific data.** Generalize before contributing — no real client names, handles, revenue, or private offer details.
