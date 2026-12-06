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
## 🔥 Latest edition — 2026-12-06

> Theme: *Quiet infrastructure upgrades — quantum-hardened tunnels, EU-hosted inference, and an open embedder for image and video search*

| Pick | What it is | Why it's on the radar |
|------|-----------|-----------------------|
| **Tailscale v1.106** | A hybrid post-quantum handshake (ML-KEM-768) layered on WireGuard | Aimed at "harvest now, decrypt later." Both ends need 1.106+, otherwise it falls back to plain WireGuard. Tailscale calls it a first step |
| **Hetzner Inference API** | EU-hosted open-weight models behind OpenAI- and Anthropic-compatible endpoints | Commercial since Dec 1 with GLM 5.3, GLM 5.3 Flash, Kolibri 1 and BGE M3. Zero retention is self-reported, and you resend full history each call |
| **Mistral Multimodal Embed (Clipstral)** | An open 1.24B encoder that embeds images, video and multilingual text in one space | Apache 2.0, released Nov 30. Benchmarks are Mistral's own and it's labeled Public Preview |

<sub>📎 Sources for this edition are listed in <a href="archive/2026-12-06.md">archive/2026-12-06.md</a>.</sub>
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
