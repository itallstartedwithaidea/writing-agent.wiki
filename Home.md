# Ghost Writer (Writing Agent)

**Draft in your own voice with AI, then check the draft for the patterns that make writing sound generated.**

Ghost Writer is a free, open-source CLI and multi-agent framework. It drafts content from a voice profile you control, then runs a 40-point check. 28 of the checks measure the text itself. The other 12 are reminders, like running a plagiarism scan or disclosing AI help, and they don't count toward the score.

**Try it:** [ahmeego.com/tools/writing-agent/](https://ahmeego.com/tools/writing-agent/) · **Latest release:** [v2.2.0](https://github.com/itallstartedwithaidea/writing-agent/releases/tag/v2.2.0)

---

## Quick Links

- [Getting Started](01-Getting-Started): installation and first run
- [Architecture Deep Dive](02-Architecture-Deep-Dive): the 5-stage pipeline
- [The 40 Checks](03-The-40-Checks-Explained): every check, and which ones are measured
- [Content Type Playbooks](04-Content-Type-Playbooks): the 12 content types
- [Voice Profiles](05-Voice-Profiles): writing your own profile
- [Platform Adapters](06-Platform-Adapters): output formats, including Word
- [Integration Guide](07-Integration-Guide): using it from code
- [Examples & Outputs](08-Examples-and-Outputs): before and after
- [Research & Citations](09-Research-and-Citations): sources behind the checks
- [Troubleshooting](10-Troubleshooting): common issues

---

## What it does

| Feature | Details |
|---------|---------|
| Content types | 12: blog, LinkedIn, Reddit post and comment, Substack, whitepaper, email, Instagram, Facebook, X, website copy, reply |
| Checks | 40 total, 28 measured from the text. Reminders show as `i` and aren't scored |
| Phrase list | 130 stock AI phrases to cut |
| Voice | 4 built-in profiles, plus your own in `config/voice-profiles.yaml` |
| Your field | List your field's terms under `qa.domain_terms` for check #25 |
| CI | `ghost check --strict` and a GitHub Action fail a build on a bad draft |
| Output | Markdown, HTML, plain text, Word |

## What it doesn't promise

No tool can guarantee what an AI detector will say. Detectors change often, and research shows they misread writing by non-native English speakers. Use the checks to make a draft better and more specific to you, and disclose AI help wherever a school, publisher or platform asks you to.

## The Ghost Protocol

1. **Controlled chaos:** real writing has uneven sentences, fragments and asides.
2. **Signature voice:** each piece uses a voice profile, not a default tone.
3. **Real information:** your numbers, examples and opinions are what make a draft worth reading.

---

Built by [John Williams](https://itallstartedwithaidea.com) · [ahmeego.com](https://ahmeego.com/)
