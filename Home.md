# Writing Agent (Ghost Writer)

Writing Agent checks a draft against published writing and shows you the lines that need work. It can also write a first draft from the facts you give it. It's free and open source.

If it's your first time here, start by checking something you've already written. That runs on your own computer, needs no AI account and tells you more about the tool than a tour would.

**Use it in your browser:** [ahmeego.com/tools/writing-agent](https://ahmeego.com/tools/writing-agent/) · **Changes:** [Changelog](https://github.com/itallstartedwithaidea/writing-agent/blob/main/CHANGELOG.md)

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
- [The Craft Library](11-Craft-Library): where the ranges come from, with results and limits

---

## What it does

| Feature | Details |
|---------|---------|
| Checks | 40 in all. 22 are measured from the text, and 18 are reminders (`i`) that aren't scored |
| Rhythm | Finds a choppy passage, punch lines and matching sentences, and quotes them |
| Ranges | Measured on 2,092 book, magazine and newspaper samples and 4,088 news articles |
| Drafting | Uses only the facts you supply and leaves `[ADD: ...]` notes for what's missing |
| Voice | A profile you describe, plus a sample of your own writing with `--sample-file` |
| Craft notes | 15 writing moves with short public-domain examples (`ghost craft`) |
| Content types | Blog, LinkedIn, Reddit post and comment, Substack, white paper, email, Instagram, Facebook, X, website copy, reply |
| CI | `ghost check --strict` and a GitHub Action |
| Output | Markdown, HTML, plain text, Word |

## What it can't do

It can't tell whether a fact is true, and it can't promise what an AI detector will say. A draft can pass and still have a pattern the checks don't know about, so read it out loud. Tell people you used AI wherever a school, publisher, client or platform asks.

---

Built by [John Williams](https://itallstartedwithaidea.com) · [ahmeego.com](https://ahmeego.com/)
