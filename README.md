# AI Scam Shield — Detect, Explain & Prevent Digital Scams

Built for **PromptWars × Sphoorthy Engineering College** ([Hack2skill](https://hack2skill.com/event/promptwars-x-sphoorthy/dashboard/submissions?utm_source=hack2skill&utm_medium=homepage)).

## Overview
**AI Scam Shield** helps users evaluate suspicious SMS messages, WhatsApp forwards, emails, payment/UPI alerts, links, and job/internship offers through a three-part framework:

- **Detect:** Classifies risk (`Low Risk`, `Suspicious`, or `High-Risk Scam`), calculates a risk score (`0–100`), and identifies the scam vector (such as UPI/KYC phishing, fake internship/job fees, courier/customs lures, or impersonation).
- **Explain:** Highlights red flags in plain language, identifies the primary manipulation hook (such as *Fear & Urgency*, *Advance-Fee Trap*, *Authority Impersonation*, or *Too-Good-To-Be-True Reward*), shows inline red-flag tags in context, and outlines a 3-step scammer playbook.
- **Prevent:** Provides actionable safety steps, URL & link inspection, a copyable warning card to share with family or friends, session scan history, and reporting channels (including `cybercrime.gov.in` and helpline `1930` in India).

## Key Features
- **Dual-Engine Analysis:** Supports live AI inference (with an optional session-stored API key) alongside an instant client-side local heuristic rule engine fallback so the app works immediately out of the box.
- **One-Click Threat Presets & "Test Your Instincts" Mode:** Includes sample scenarios (*Fake Internship*, *UPI/KYC Scam*, *Courier Lure*, and *Legitimate*) plus an interactive scam spotter challenge.
- **URL & Link Inspector:** Extracts links from messages and flags shortened URLs, uncommon/high-risk TLDs, non-HTTPS links, and lookalike or non-official domains.
- **Editable System Prompt Drawer & Shareable Warning Card:** Lets users inspect/customize the underlying *Detect • Explain • Prevent* system prompt and copy a family-friendly warning summary.

## Submission & Links
- **Event:** PromptWars × Sphoorthy Engineering College (Hack2skill)
- **GitHub Repository:** https://github.com/5634saishashank/ai-scam-shield
- **Live Deployed Demo:** https://ai-scam-shield-olive.vercel.app
