# Content Type Playbooks

Ghost Writer supports 18 content types. Each has platform-specific constraints, structure, and best practices. Use this guide to choose the right type and optimize output.

---

## Overview Table

| Type | Platform | Max Chars | Truncation | Format | Best Length | Perplexity/Burstiness |
|------|----------|-----------|------------|--------|-------------|------------------------|
| linkedin | LinkedIn | 3,000 | 140 | plain | 300–1200 chars | Voice-dependent |
| twitter | X / Twitter | 280 / 25K | — | plain | 200–280 chars | High burstiness |
| reddit | Reddit | 40,000 | — | markdown | 400–1500 words | Medium |
| reddit-comment | Reddit Comment | 10,000 | — | markdown | 50–300 words | High |
| instagram | Instagram | 2,200 | 125 | plain | 125–500 chars | Medium |
| facebook | Facebook | 63,206 | 125 mobile | plain | 40–250 chars | Medium |
| substack | Substack | unlimited | — | html | 800–3000 words | Medium |
| email | Email | — | — | html+plain | 50–300 words | Voice-dependent |
| blog | Blog Post | unlimited | — | markdown | 800–2500 words | Medium |
| whitepaper | White Paper | unlimited | — | markdown | 2000–5000 words | Higher |
| website | Website Copy | unlimited | — | html | 300–800 words | Medium |
| reply | Reply | context | — | context-matched | 50–200 words | High |
| tiktok | TikTok | 4,000 | 100 | plain | 100–300 chars | High |
| youtube | YouTube | 5,000 | 200 | plain | 200–1000 chars | Medium |
| threads | Threads | 500 | 500 | plain | 100–500 chars | High |
| medium | Medium | unlimited | — | markdown | 800–2500 words | Medium |
| gbp | Google Business Profile | 1,500 | — | plain | 150–300 chars | Medium |
| pinterest | Pinterest | 500 | — | plain | 100–300 chars | Medium |

---

## LinkedIn

| Attribute | Value |
|-----------|-------|
| **Platform** | LinkedIn |
| **Max chars** | 3,000 |
| **Truncation** | First 140 chars visible before "see more" |
| **Format** | Plain text, no markdown |
| **Structure** | hook → insight → proof → CTA |
| **Best length** | 300–1200 chars |
| **Hashtags** | Max 3, at end |
| **Comments** | Max 1,250 chars |
| **Key rules** | No markdown; line breaks only; front-load hook |

**Perplexity/burstiness:** Use `john-williams` or `agency` for professional tone. Target high burstiness for engagement.

---

## X / Twitter

| Attribute | Value |
|-----------|-------|
| **Platform** | X (Twitter) |
| **Max chars** | 280 (standard), 25,000 (premium) |
| **Format** | Plain |
| **Structure** | hook → punch; thread format (1/n) |
| **Best length** | 200–280 chars |
| **Key rules** | Thread format for long content; punchy single tweets |

**Perplexity/burstiness:** High burstiness; fragments work well.

---

## Reddit

| Attribute | Value |
|-----------|-------|
| **Platform** | Reddit |
| **Max chars** | 40,000 |
| **Title max** | 300 |
| **Format** | Markdown |
| **Structure** | context → thesis → evidence → discussion |
| **TL;DR** | Add if &gt;300 words |
| **Best length** | 400–1500 words |
| **Key rules** | Markdown allowed; TL;DR for long posts; subreddit-aware tone |

**Perplexity/burstiness:** Medium; avoid corporate speak.

---

## Reddit Comment

| Attribute | Value |
|-----------|-------|
| **Platform** | Reddit |
| **Max chars** | 10,000 |
| **Format** | Markdown |
| **Structure** | direct answer → supporting detail |
| **Best length** | 50–300 words |
| **Key rules** | Conversational; match thread context |

---

## Instagram

| Attribute | Value |
|-----------|-------|
| **Platform** | Instagram |
| **Max chars** | 2,200 |
| **Truncation** | 125 |
| **Hashtags** | Max 5 |
| **Emoji weight** | 2 chars each |
| **Format** | Plain |
| **Structure** | hook → story → CTA → hashtags |
| **Best length** | 125–500 chars |
| **Key rules** | 3–5 hashtags; emojis count as 2 chars; visual-first |

---

## Facebook

| Attribute | Value |
|-----------|-------|
| **Platform** | Facebook |
| **Max chars** | 63,206 |
| **Truncation** | 125 mobile, 477 desktop |
| **Format** | Plain |
| **Structure** | hook → value → engagement question |
| **Best length** | 40–250 chars |
| **Key rules** | Front-load; mobile truncates early |

---

## Substack

| Attribute | Value |
|-----------|-------|
| **Platform** | Substack |
| **Max chars** | Unlimited |
| **Format** | HTML |
| **Structure** | hook → H2/H3 sections → pull quotes → CTA |
| **Best length** | 800–3000 words |
| **Key rules** | H2/H3 hierarchy; pull quotes; newsletter CTA |

---

## Email

| Attribute | Value |
|-----------|-------|
| **Platform** | Email |
| **Subject max** | 60 chars |
| **Preheader max** | 90 chars |
| **Format** | html+plain |
| **Structure** | subject → preheader → greeting → body → CTA → sign-off |
| **Best length** | 50–300 words |
| **Key rules** | Subject &lt;60; preheader &lt;90; clear CTA |

---

## Blog Post

| Attribute | Value |
|-----------|-------|
| **Platform** | Blog |
| **Meta desc max** | 160 |
| **Format** | Markdown |
| **Structure** | H1 → intro hook → H2 sections → conclusion → meta |
| **Best length** | 800–2500 words |
| **Key rules** | H2/H3; meta description &lt;160; SEO-friendly |

---

## White Paper

| Attribute | Value |
|-----------|-------|
| **Platform** | White Paper |
| **Format** | Markdown |
| **Structure** | exec summary → problem → methodology → findings → recommendations → citations |
| **Best length** | 2000–5000 words |
| **Key rules** | Executive summary; citations; data-driven |

---

## Website Copy

| Attribute | Value |
|-----------|-------|
| **Platform** | Website |
| **Format** | HTML |
| **Structure** | headline → subhead → benefits → social proof → CTA |
| **Best length** | 300–800 words |
| **Key rules** | Conversion-focused; clear CTAs |

---

## Reply

| Attribute | Value |
|-----------|-------|
| **Platform** | Context-matched |
| **Format** | Context-matched |
| **Structure** | acknowledgment → direct answer → supporting point |
| **Best length** | 50–200 words |
| **Key rules** | Match thread/email context; acknowledge prior message |

---

## TikTok

| Attribute | Value |
|-----------|-------|
| **Platform** | TikTok |
| **Max chars** | 4,000 |
| **Truncation** | 100 |
| **Hashtags** | Max 5 |
| **Format** | Plain |
| **Structure** | hook (first line) → context → CTA → hashtags |
| **Best length** | 100–300 chars |
| **Key rules** | Hook-first; first line critical |

---

## YouTube Description

| Attribute | Value |
|-----------|-------|
| **Platform** | YouTube |
| **Max chars** | 5,000 |
| **Truncation** | 200 |
| **Format** | Plain |
| **Structure** | summary → timestamps → links → about → tags |
| **Best length** | 200–1000 chars |
| **Key rules** | Timestamps; chapters; links; about section |

---

## Threads

| Attribute | Value |
|-----------|-------|
| **Platform** | Threads |
| **Max chars** | 500 |
| **Format** | Plain |
| **Structure** | Complete thought in 500 chars |
| **Best length** | 100–500 chars |
| **Key rules** | Single post; complete thought |

---

## Medium

| Attribute | Value |
|-----------|-------|
| **Platform** | Medium |
| **Max tags** | 5 |
| **Format** | Markdown |
| **Structure** | hook → sections → conclusion |
| **Best length** | 800–2500 words |
| **Subtitle** | Yes |
| **Key rules** | 5 tags; subtitle; H2/H3 structure |

---

## Pinterest

| Attribute | Value |
|-----------|-------|
| **Platform** | Pinterest |
| **Max chars** | 500 |
| **Format** | Plain |
| **Structure** | benefit → description → keywords |
| **Best length** | 100–300 chars |
| **Key rules** | Keyword-rich; no hashtag spam |

---

## Google Business Profile

| Attribute | Value |
|-----------|-------|
| **Platform** | GBP |
| **Max chars** | 1,500 |
| **Format** | Plain |
| **Structure** | update/offer → details → CTA button |
| **CTA types** | Learn More, Book, Order, Call, Sign Up |
| **Best length** | 150–300 chars |
| **Key rules** | CTA buttons; local focus |
