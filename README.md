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
## 🔥 Latest edition — 2026-12-22

> Theme: *The login layer is the target — two exploited authorization bugs, and an open coding model whose best numbers are self-reported*

| Pick | What it is | Why it's on the radar |
|------|-----------|-----------------------|
| **Drupal core JSON:API CVE-2026-154269** | Unauthenticated access-control flaw that exposes restricted data; Drupal says it's exploited | One-off patch for end-of-life Drupal 10. Only sites with JSON:API enabled are affected. Reports differ on KEV status, so check the catalog |
| **SAP NetWeaver AS ABAP CVE-2026-120017** | Max-severity SAML signature bypass that lets an unauthenticated attacker log in as a privileged user | Scripted exploitation a month after the November patch; on KEV since Dec 16. Fix is SAP Note 3849308, disabling SAML is a stopgap |
| **Amazon Ergo** | Open-weight 1.1T MoE (55B active) coding model, on Hugging Face and Bedrock | Frontier-scale and self-hostable, but headline benchmarks are Amazon's own and license coverage conflicts. Read the license |

<sub>📎 Sources for this edition are listed in <a href="archive/2026-12-22.md">archive/2026-12-22.md</a>.</sub>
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
