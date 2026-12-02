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
## 🔥 Latest edition — 2026-12-02

> Theme: *A big open-weight model lands at re:Invent while two patched RCEs keep getting exploited*

| Pick | What it is | Why it's on the radar |
|------|-----------|-----------------------|
| **Amazon Ergo** | Amazon's first in-house open-weight model: 1.1T-parameter MoE, ~55B active, aimed at long-horizon coding agents | Announced at re:Invent Dec 1, weights on Hugging Face, live on Bedrock and Kiro. Amazon itself says it trails the top closed models |
| **WP Rocket CVE-2026-125812** | Unauthenticated path traversal to PHP execution in the WordPress plugin, CVSS 9.8. Fixed in 3.24.2 | Exploitation reported from Nov 25, six days after the patch. Unpatched sites are the target |
| **Java4Shell CVE-2026-114938** | Heap out-of-bounds write in HotSpot's C2 Base64 intrinsic on x86-64, tied to AVX-512 CPUs | Disclosed by Calif Nov 17, fixed in Oracle's November CPU. Scores vary by source, so check your own JDK build |

<sub>📎 Sources for this edition are listed in <a href="archive/2026-12-02.md">archive/2026-12-02.md</a>.</sub>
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
