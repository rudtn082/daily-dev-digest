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
## 🔥 Latest edition — 2026-11-29

> Theme: *Slimmer, boxed-in, local agents*

| Pick | What it is | Why it's on the radar |
|------|-----------|-----------------------|
| **Gemini API Tool Retrieval** | Preview feature: mark tools `defer_loading` and the API fetches full schemas only for tools a task needs | Targets token bloat and tool-picking drift in agents with big tool lists. Interactions API only, Gemini 3.6+, no GA date; savings figures in circulation are not Google's |
| **AWS Nitro Sandboxes** | Lightweight child VMs with their own kernel for EKS pods, ECS tasks or EC2 workloads | Launched Nov 9 with agents that run untrusted code as a stated use case. No independent benchmarks yet; attestation checks are yours to set up |
| **MachineAuth** | Self-hosted OAuth 2.0 server that issues short-lived JWTs to agents via client credentials | Replaces shared long-lived API keys. The Show HN title says "Google login", but it is machine-to-machine auth. Early project; read the code first |
| **Nvidia RTX Spark desktops** | Compact ASUS, Dell and MSI PCs with up to 128GB unified memory for local models | On sale since Nov 18 for running agents locally. Prices differ by source and Windows-on-Arm app compatibility varies |

<sub>📎 Sources for this edition are listed in <a href="archive/2026-11-29.md">archive/2026-11-29.md</a>.</sub>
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
