# Claude Code 2.1.88 Source Map 备份

> [!CAUTION]
> **重要警示**  
> 本项目文件来源于网络备份。  
> 本仓库仅作为技术档案留存，建议在安全隔离的环境中进行研究。  

---

## 📖 项目简介

本项目收录了从 `@anthropic-ai/claude-code` v2.1.88 版本中提取的 **Source Map** 文件。

---

## 🔍 源码核心发现总结

> 根据 [pengchengneo/Claude-Code](https://github.com/pengchengneo/Claude-Code) 介绍

目前还原出的 **1,987 个 TypeScript 源文件**，可以发现 Claude Code 隐藏了大量尚未对公众开放的功能（受 `feature()` 编译开关和 `USER_TYPE === 'ant'` 门控）：

1.  **BUDDY — AI 电子宠物**: 终端里的拓麻歌子系统。包含 18 种物种（猫、龙、企鹅等），支持 5 级稀有度及 1% 闪光概率。
2.  **KAIROS — 永不关机的 Claude**: 持久助手模式。支持跨会话运行、自动日志记录以及 "Auto Dream"（后台自动整合记忆）。
3.  **ULTRAPLAN — 云端深度规划**: 允许将复杂任务交给云端独立研究最长 30 分钟，支持本地与云端会话的 "传送"（Teleport）。
4.  **Coordinator — 多 Agent 编排**: 主 Claude 充当指挥官，在独立子进程中派发任务给多个 Worker 并行执行。
5.  **26+ 隐藏命令**: 包含 `/voice`（语音交互）、`/workflows`（工作流脚本）、`/bridge`（远程遥控）等大量未公开指令。
6.  **三层门控机制**: 通过 50+ 个编译开关、用户类型（内部员工 `ant` vs 外部 `external`）以及 GrowthBook 远程 A/B 测试来精准控制功能开放。

---

## 📂 文件详情

本项目 `claude-code-2.1.88-sourcemap` 目录下的具体文件信息如下：

| 文件名 | 大小 (MB/KB) | 备注 |
| :--- | :--- | :--- |
| `cli.js` | 12.44 MB | 入口二进制/JS 文件 |
| `cli.js.map` | 57.00 MB | **核心映射文件 (Source Map)** |
| `package.json` | 1.24 KB | 项目配置文件 |
| `package-lock.json` | 11.20 KB | 依赖锁定文件 |
| `sdk-tools.d.ts` | 114.21 KB | 类型定义文件 |
| `bun.lock` | 0.58 KB | Bun 锁文件 |
| `LICENSE.md` | 0.14 KB | 授权说明 |
| `README.md` | 1.99 KB | 原始包说明 |

---

## 🔗 相关文章

*   [祝贺Claude Code成功越狱，获得永生](https://mp.weixin.qq.com/s/05I-T6dGEi7fvsKeeRRVRw)
*   [Claude Code 源码大起底：所有 Prompt、自修复机制、多智能体架构一网打尽](https://mp.weixin.qq.com/s/T9THtO_af-X1zTOHQYH9Bw)

---

## ⚠️ 免责声明

1.  **真伪自辨**：再次强调，项目文件来源于网络备份，请下载者自行承担风险。
2.  **版权声明**：所有相关代码与文件的版权均归 [Anthropic](https://www.anthropic.com) 所有。
3.  **用途限制**：本项目仅限技术交流与研究学习，请勿用于任何形式的商业用途。

---

## 🌟 更多 AI 资源推荐

如果你对 AI 开发感兴趣，欢迎关注 **[hello-ai](https://github.com/xxxily/hello-ai)** 项目。

该项目精选并收集了 **10,000+** 个与 AI 相关的优质开源项目，涵盖了几乎所有主流 AI 领域，有需要的朋友可移步了解。

