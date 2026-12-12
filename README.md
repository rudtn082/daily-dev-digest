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
## 🔥 Latest edition — 2026-12-12

> Theme: *Fewer moving parts — an identity-sync escalation path, agents as plain directories, and a harness with a single primitive*

| Pick | What it is | Why it's on the radar |
|------|-----------|-----------------------|
| **Entra Connect "SyncJacking" (CVE-2026-20961)** | A flaw that turns on-prem AD privileges into cloud admin via directory sync hard matching | Publicly disclosed before its December 8 fix; rated CVSS 7.2, "exploitation less likely", no exploitation reported. Upgrade Entra Connect and read the advisory |
| **Vercel eve 1.0** | An Apache-2.0 TypeScript framework where an agent is a directory | Now generally available after a June preview. The latency gain (about 3s to 0.4s per turn) is Vercel's own benchmark |
| **JAZ** | A minimal agent harness built around one LLM primitive, `invoke` | MIT CSAIL paper plus open-source repo; benchmark wins are the authors' claims and community traction is minimal so far |

<sub>📎 Sources for this edition are listed in <a href="archive/2026-12-12.md">archive/2026-12-12.md</a>.</sub>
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
