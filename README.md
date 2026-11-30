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
## 🔥 Latest edition — 2026-11-30

> Theme: *Patch the control plane, then plug Gemini into your agent*

| Pick | What it is | Why it's on the radar |
|------|-----------|-----------------------|
| **Puppet CVE-2026-115731** | Deserialization RCE in Puppet Server report processing; any CA-signed agent cert can trigger it | Server often holds the fleet's CA key. CISA lists it as exploited, federal deadline is Dec 1, public PoC reported. Patches out since Nov 3 |
| **Cisco Expressway CVE-2026-76466** | Unauthenticated root command execution, CVSS 9.8, clustered deployments only | No workaround, fix is X15.5.20. Attacks reported soon after PoC appeared; sources disagree on KEV status, so check the live catalog |
| **Gemini API CLI** | Stateless, dependency-free CLI that lets coding agents like Claude Code, Codex or Cursor call Gemini models | Wire it in via AGENTS.md or CLAUDE.md. Separate from the 2025 Gemini CLI agent; reported as preview |

<sub>📎 Sources for this edition are listed in <a href="archive/2026-11-30.md">archive/2026-11-30.md</a>.</sub>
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
