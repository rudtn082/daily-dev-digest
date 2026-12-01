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
## 🔥 Latest edition — 2026-12-01

> Theme: *Admin tools and collaboration servers are the week's KEV entries*

| Pick | What it is | Why it's on the radar |
|------|-----------|-----------------------|
| **Project MONAI MONAI Label CVE-2026-133968** | Unauthenticated path traversal; files written outside the datastore, potentially RCE. CVSS 9.8 | On CISA KEV since Nov 23. Its EPSS of 62.7% was the highest in the week's batch |
| **Vates Xen Orchestra CVE-2026-133469** | Auth bypass: a token with an empty JSON object grants admin actions. CVSS 9.8 | On KEV since Nov 25, EPSS 33.3%. It manages hypervisors, so a bypass reaches every VM |
| **Mitel MiCollab CVE-2026-133303 / CVE-2026-133323** | Unauthenticated XML injection and OS command injection in the AWV conferencing component, CVSS 9.8 each | Both added to KEV Nov 25. Two bugs in one component suggests more may follow |
| **HPE Juniper Session Smart CVE-2026-103406** | OS command injection via a crafted salt minion ID, runs as root, CVSS 9.8 | On KEV since Nov 25. Network controllers often patch slower than servers |

<sub>📎 Sources for this edition are listed in <a href="archive/2026-12-01.md">archive/2026-12-01.md</a>.</sub>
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
