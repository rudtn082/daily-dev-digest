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
## 🔥 Latest edition — 2026-12-10

> Theme: *A patch isn't the finish line — an Exchange zero-day with no fix, an Azure fix that leaves stolen secrets live, and a small model that picks instead of writes*

| Pick | What it is | Why it's on the radar |
|------|-----------|-----------------------|
| **Exchange OWA zero-day (CVE-2026-145693)** | An exploited XSS flaw in Outlook on the web on self-managed Exchange Server | Microsoft has no security update yet; the stopgap is a CSP mitigation via the EM service or EOMT. Exchange Online is not affected |
| **Azure API Management CVE-2026-139934** | A CVSS 9.8 incorrect-authorization bug in the Classic tiers, exploited in the wild | Microsoft's server-side fix doesn't revoke secrets already exposed, so APIM and referenced Key Vault secrets need rotating |
| **NVIDIA Nemotron 3.5 Decision** | An 8B open-weight model that scores developer-supplied options in one forward pass | Previewed with Nemotron 4 and reported for mid-December, so not out yet. A cheap routing layer if it ships as described |

<sub>📎 Sources for this edition are listed in <a href="archive/2026-12-10.md">archive/2026-12-10.md</a>.</sub>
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
