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
## 今天 — 2026-11-29

更精简、更隔离、跑在本地的智能体。

| 精选 | 是什么 | 为什么上了雷达 |
|------|-----------|-----------|
| **Gemini API Tool Retrieval** | 预览功能:给工具加上 `defer_loading`,API 只为当前任务需要的工具获取完整 schema | 针对工具众多的智能体的 token 浪费和选工具准确率下降。仅限 Interactions API,需 Gemini 3.6 及以上,尚无 GA 时间。外面流传的节省数字并非 Google 官方数据 |
| **AWS Nitro Sandboxes** | 为 EKS Pod、ECS 任务或 EC2 工作负载提供带独立内核的轻量子虚拟机 | 11 月 9 日发布,明确把运行不可信代码的智能体作为用途。暂无独立基准测试,证明(attestation)校验需自行配置 |
| **MachineAuth** | 自托管 OAuth 2.0 服务器,通过客户端凭据流向智能体签发短期 JWT | 用来取代长期共享的 API 密钥。Show HN 标题写的是"Google login",实际是机器对机器认证。项目尚早,先读代码再用 |
| **Nvidia RTX Spark 台式机** | ASUS、Dell、MSI 的紧凑型 PC,最高 128GB 统一内存,面向本地模型 | 11 月 18 日开售,用于在本地运行智能体。各来源报价不一,Windows on Arm 的应用兼容性也参差不齐 |

<sub>今日来源见 <a href="../archive/2026-11-29.md">archive/2026-11-29.md</a>。</sub>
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
