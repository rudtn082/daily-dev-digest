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
## 🔥 Latest edition — 2026-12-21

> Theme: *Patching doesn't end the incident — two exploited bugs where attackers keep access, and an agent model that keeps getting re-cut*

| Pick | What it is | Why it's on the radar |
|------|-----------|-----------------------|
| **Fortinet FortiWeb CVE-2026-142383** | CVSS 9.8 path traversal in the WAF; attackers create admin accounts that survive the upgrade | On CISA KEV. Patched Dec 9, so upgrading isn't enough: audit admin accounts. Check Fortinet's advisory for versions |
| **Veeam Service Provider Console CVE-2026-58073** | Authentication bypass (plus a path traversal, CVE-2026-58072) in the backup-management console, exploited | In the Dec 16 KEV batch of 22. Backup consoles are ransomware staging points. Same batch has a SAP NetWeaver forged-SAML bug. Dates vary by source |
| **DeepSeek V4.1-Flash-1214** | Dec 14 Flash checkpoint tuned for long computer use and parallel tool calls, same `deepseek-flash` API name | Third Flash snapshot in ~3 months, so the model behind the name keeps moving. Open-weight status is disputed; check the model card |

<sub>📎 Sources for this edition are listed in <a href="archive/2026-12-21.md">archive/2026-12-21.md</a>.</sub>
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
