<!-- LANG-SWITCH -->
[English](../README.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · **中文**

# Daily Dev Digest

横跨开发与 AI，每天挑几个值得一看的新工具、仓库和想法，简短记录。
每天几条，各用一行说明为什么引起我注意。四种语言。

<sub>语言: [English](../README.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · 中文 · 许可: [CC0-1.0](../LICENSE)</sub>

---

## 这是什么

每天上新的东西太多，跟不完。这就是我的过滤器 —— 每天 3~5 条，各用一行说明为何值得一点。
不限主题：智能体、基础设施、小而巧的工具、模型，偶尔还有奇怪的实验。
每天的清单都冻结在归档里 —— 不会事后悄悄改写。

与所列项目无关。这里的条目是指路，不是推荐 —— 自己去看，自己判断。

---

<!-- LATEST:START -->
## 今天 — 2026-12-10

打补丁不是终点的一天。还没有补丁的 Exchange 零日、修复后泄露的密钥依然有效的 Azure、只做选择不写文字的小模型。

| 精选 | 是什么 | 为什么上了雷达 |
|------|-----------|-----------|
| **Exchange OWA 零日 (CVE-2026-145693)** | 自建 Exchange Server 的 Outlook on the web 中正被利用的 XSS 漏洞 | 暂无安全更新。临时办法是通过 EM 服务或 EOMT 应用 CSP 缓解。Exchange Online 不受影响 |
| **Azure API Management CVE-2026-139934** | Classic 层级中 CVSS 9.8 的授权错误,已被实际利用 | Microsoft 的服务端修复不会让已暴露的密钥失效,需要轮换 APIM 及其引用的 Key Vault 密钥 |
| **NVIDIA Nemotron 3.5 Decision** | 一次前向传播就给开发者提供的选项打分的 8B 开放权重模型 | 随 Nemotron 4 预告,据报道 12 月中旬发布,尚未上线。若如报道所述,可作廉价的路由层 |

<sub>今日来源见 <a href="../archive/2026-12-10.md">archive/2026-12-10.md</a>。</sub>
<!-- LATEST:END -->

---

## 归档

往期都在 [`archive/`](../archive/)，命名为 `YYYY-MM-DD.md`。往回翻、对比日期、grep 你依稀记得的工具。

---

## 怎么挑的

- 每天 3~5 条，最多 5 条。没什么亮眼的日子就少放。
- 不重复 —— 每条都对照归档里已有的。
- 比起人尽皆知的大项目，优先正在上升的。
- 没有付费位、没有联盟链接，没有例外。

想推荐一条，或自己复制一份来跑？见 [`CONTRIBUTING.md`](../CONTRIBUTING.md)。

## 许可

正文采用 [CC0-1.0](../LICENSE) —— 公有领域，随便用。工具名与商标归各自所有者。
