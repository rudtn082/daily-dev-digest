<!-- LANG-SWITCH -->
**English** · [한국어](i18n/README.ko.md) · [日本語](i18n/README.ja.md) · [中文](i18n/README.zh.md)

# Daily Dev Digest

A short daily list of new tools, repos, and ideas worth a look — across dev and AI.
A few picks a day, one line each on why they caught my eye, kept in four languages.

<sub>Read in: English · [한국어](i18n/README.ko.md) · [日本語](i18n/README.ja.md) · [中文](i18n/README.zh.md) · License: [CC0-1.0](LICENSE)</sub>

---

## The idea

Too much ships every day to keep up with. This is my filter: three to five things a day,
one line each on why they're worth a click. No single topic — agents, infra, small clever
tools, models, the occasional odd experiment. Every day's list is frozen in the archive,
so nothing gets quietly rewritten later.

Not affiliated with anything listed. A mention here is a pointer, not a recommendation —
go look and decide for yourself.

---

<!-- LATEST:START -->
## 🔥 Latest edition — 2026-12-14

> Theme: *The tools that run your builds and tickets are the new front door — and agents get a leash*

| Pick | What it is | Why it's on the radar |
|------|-----------|-----------------------|
| **Ivanti ITSM CVE-2026-126124** | Unauthenticated deserialization RCE in Ivanti IT Service Management, CVSS 10.0 | Disclosed December 8 with three SQLi fixes alongside. Fixed-version mapping varies by source, so check Ivanti's advisory |
| **JetBrains TeamCity CVE-2026-136858** | Auth bypass (CVSS 9.1) that lets anyone reaching an on-prem server impersonate a build agent | Puts CI secrets at risk. Fixed in 2026.1.7 / 2026.2.3 / 2026.3; Cloud unaffected. Exploitation reports conflict |
| **Crust** | Local gateway that intercepts and blocks risky agent tool calls (e.g. reading `.env`) | Resurfaced in this week's agent-safety feeds. Launch date unknown, and its license is source-available, so read it first |

<sub>📎 Sources for this edition are listed in <a href="archive/2026-12-14.md">archive/2026-12-14.md</a>.</sub>
<!-- LATEST:END -->

---

## Archive

Past days live in [`archive/`](archive/) as `YYYY-MM-DD.md`. Browse back, diff the days,
or grep for something you half-remember.

---

## How picks are chosen

- Three to five a day, five at most. Fewer when nothing really stands out.
- No repeats — each pick is checked against everything already in the archive.
- Prefer things on the way up over the giants everyone already knows.
- No sponsored slots, no affiliate links, no exceptions.

Want to suggest one, or run your own copy? See [`CONTRIBUTING.md`](CONTRIBUTING.md).

## License

Text here is [CC0-1.0](LICENSE) — public domain, use it however. Tool names and trademarks
belong to their owners.
