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
## 🔥 Latest edition — 2026-12-25

> Theme: *Holiday-week catch-up — two exploited edge/identity bugs and one big open MoE that slipped past earlier editions*

| Pick | What it is | Why it's on the radar |
|------|-----------|-----------------------|
| **Ping Identity PingAM CVE-2026-133146** | CVSS 9.5 self-service registration flaw; unauthenticated reserved-username registration can grant temporary elevated access | On CISA KEV since Dec 17. Sources disagree on affected versions, so check Ping's advisory SECADV202609 |
| **Barracuda ESG CVE-2026-151754** | Unauthenticated command injection in the Email Security Gateway web interface, exploited for root and log wiping | Separate from the Nov 2 ESG flaws, so those patches don't cover it. Fix is BNSF-40690 (9.4.0.033) |
| **Ling 3.2 Flash** | Ant Group's 560B MoE (about 25B active), reportedly MIT-licensed, 1M context | Large open option for long-horizon coding agents. Benchmarks are self-reported; confirm the license on the HF card |

<sub>📎 Sources for this edition are listed in <a href="archive/2026-12-25.md">archive/2026-12-25.md</a>.</sub>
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
