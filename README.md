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
## 🔥 Latest edition — 2026-12-13

> Theme: *Appliances at the edge are being exploited again, and a small-active-parameter open model lands*

| Pick | What it is | Why it's on the radar |
|------|-----------|-----------------------|
| **Cisco Secure Email Gateway CVE-2026-131530** | An Anti-Spam engine code-injection bug that gives an unauthenticated attacker root via SMTP headers | Exploited in the wild and in CISA KEV since December 9. Cisco scores it Medium (6.5) but rates impact Critical. Fix is an engine update to 3.13.3-118+, no workaround |
| **F5 BIG-IP APM CVE-2026-145717** | Pre-auth code execution in BIG-IP APM's traffic microkernel when a VDI profile is configured | F5 confirms exploitation; added to KEV December 9. Attack details are unpublished and version ranges vary by source, so check F5's advisory |
| **Qwen4-35B-A3B** | Alibaba's open multimodal MoE: 35B total, ~3B active, reported 1M-token context | Weights are out on Hugging Face, so it's a local-run candidate. License, pricing and benchmarks differ across sources, so verify before relying on it |

<sub>📎 Sources for this edition are listed in <a href="archive/2026-12-13.md">archive/2026-12-13.md</a>.</sub>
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
