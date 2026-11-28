# ForgeAgent 项目资源

更新日期：2026-11-28。

## GitHub

- 当前仓库：[Gloryccccccccc/ForgeAgent](https://github.com/Gloryccccccccc/ForgeAgent)。
- 原仓库名：`Gloryccccccccc/Arbor`，沿用同一仓库，身份 ID 为 `R_kgDOVqmqtA`，保留历史。
- 仓库内现有 `src/arbor` 是旧实现；当前没有完成包名重命名或 ForgeAgent 新方案开发。

## 飞书文档

沿用下列既有文档与链接。当前在线名称和正文尚未同步：2026-11-28 操作时，用户身份认证返回 `need_user_authorization`；尝试重新授权又返回缺少 `client_secret`。原 CLI 应用 `cli_aa7952e357b85c10` 缺少应用密钥，用户令牌也不存在。需先在本机恢复该应用的 CLI 配置，再完成用户授权。没有创建新应用、变更身份策略或覆盖飞书原文。

| 文档用途 | 链接 | 当前内容定位 |
| --- | --- | --- |
| 项目入口（原 Arbor 项目） | [项目主页](https://my.feishu.cn/wiki/UICjwslm2iPSoQkHsspcuTLvn4f) | 待改名为 ForgeAgent 项目并增加接续说明 |
| 01 项目定位与设计原则 | [打开](https://my.feishu.cn/wiki/Y6Hyww1KyinVHhktxKKcQAc0nBx) | Arbor 历史参考，待加接续提示 |
| 02 架构与技术选型 | [打开](https://my.feishu.cn/wiki/MVcSw6YH3iTwg3koMmNcQQQtnHe) | Arbor 历史参考，待加接续提示 |
| 03 Agent Loop 与工具执行 | [打开](https://my.feishu.cn/wiki/OjAwwwC6WiJUflkcnMncz4CanLd) | Arbor 历史参考，待加接续提示 |
| 04 会话、记忆与上下文压缩 | [打开](https://my.feishu.cn/wiki/QDUhw01hVi5PiQkijsvcM2A4nVg) | Arbor 历史参考，待加接续提示 |
| 05 执行后端、权限与恢复 | [打开](https://my.feishu.cn/wiki/Jzyrw5r9wiy7WTkLGcJc2tngnyd) | Arbor 历史参考，待加接续提示 |
| 06 方案对比与面试准备 | [打开](https://my.feishu.cn/wiki/D4DUwUR35ieKHYk4OStcGREsnSR) | Arbor 历史参考，待加接续提示 |
| 07 开发路线与评估 | [打开](https://my.feishu.cn/wiki/AhsUwn4fFibLDKkbsQOcbfq0nuf) | Arbor 历史参考，待加接续提示 |

历史测试、真实模型烟测和版本号属于当时的 Arbor 实现，不移植为 ForgeAgent 新方案的完成证据。原文、流程图、评论和节点归属保留，不批量覆盖。

## 本地位置

- 新项目：`E:/项目/ForgeAgent`。
- 旧项目保留：`E:/项目/Arbor`；其 Git origin 已指向改名后的仓库，源码未改。
- 新技术方案：`E:/项目/CodeAgent_技术方案.md`，并复制到当前项目本地 `docs/forgeagent-design.md`。
- 新会话提示词：`E:/项目/CodeAgent_新会话提示词.md`，并复制到当前项目本地 `docs/new-chat-prompt.md`。
- 旧本地设计与同步记录仍在 `E:/项目/Arbor/docs`、`E:/项目/Arbor/.work`。

沿用历史仓库的约定：设计正文 `docs/` 暂时仅本地保存，不上传 GitHub。GitHub 保存项目代码、README 与本资源索引。没有复制 `.env.local`、密钥或旧运行会话。

## 后续飞书同步范围

1. 重新授权后读取在线现状，保留原文快照与资源引用。
2. 原地把项目入口标题改为“ForgeAgent 项目”，保留原 wiki/document token。
3. 在主页增加新定位、仓库链接、本地位置及“新方案待实现、旧内容作为历史参考”的说明。
4. 子文档保留原内容，在开头添加项目接续提示，避免把旧实现描述成新方案。
5. 每次写入后重新读取验证，成功后更新本索引和迁移记录。
