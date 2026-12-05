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
## 🔥 Latest edition — 2026-12-05

> Theme: *Lock down your PLC's engineering port, wait for Nemotron 4, and try a 1.0 Python type checker*

| Pick | What it is | Why it's on the radar |
|------|-----------|-----------------------|
| **CODESYS Control Runtime CVE-2026-127148** | A critical out-of-bounds write (CVSS 3.1 9.8) in industrial controller runtimes, reachable without authentication | Fixed in 3.5.22.50; the Linux-style 4.24.0.0 build was only planned for December. No confirmed exploitation, but a researcher holds a working exploit. Keep the online protocol off the internet |
| **NVIDIA Nemotron 4** | An open-weight model family for long-running coding and knowledge agents | Announced Dec 1; Super is expected early 2027, with Ultra and Lightning after. The 5x throughput figure is NVIDIA's own claim |
| **ty 1.0** | Astral's Rust-based Python type checker and language server | Astral now says it's ready to recommend for production use. Worth trying on a branch against mypy or Pyright |
| **Claude Managed Agents on Amazon Bedrock** | A hosted agent runtime from Anthropic, available on Bedrock | In preview since Dec 1 across 14 AWS Regions, with no charge beyond models and AWS resources. Preview terms can change |

<sub>📎 Sources for this edition are listed in <a href="archive/2026-12-05.md">archive/2026-12-05.md</a>.</sub>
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
