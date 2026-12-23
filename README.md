# plugins-marketplace

Sesame Hut 的插件索引。各插件的工具支持范围和安装方式以其说明为准。

## 使用（Claude Code）

```bash
/plugin marketplace add sesamehut/plugins-marketplace
/plugin install <plugin-name>@sesamehut-plugins
```

当前插件：

| 插件 | 版本 | 描述 |
|------|------|------|
| `sonara` | 0.1.0 | SONARA 音频库工作流 skill 集合 |
| `agent-config-bridge` | 0.1.0 | Claude Code / Codex 项目级 agent 配置桥：只读漂移哨兵，以及计划确认后才落盘的同步；覆盖项目 skill、入口指令、规则分片与 hook 意图 |
| `casement` | 0.0.1-alpha.12 | Alpha 测试版：虚拟机开通、代理协议配置与连接维护，可按需配置使用者提供的住宅 ISP 出口；支持 Claude Code / Codex |
| `llm-gateway` | 0.8.0 | 团队 LLM 网关的接入规范：在任意仓库里经网关、用各家官方 SDK 调用 GPT、Claude 和 Gemini，包括语音转文字、实时字幕和用 Gemini Omni 生成视频，以及按 Google 的做法用 Nano Banana 生成和编辑图像，并说明怎样用 GitHub 登录自助领 key，维护者直接建项目、改白名单；支持 Claude Code / Codex |
| `loft` | 0.2.0 | 工作室在 Loft 上共用任务看板的用法：建任务前先查，说明里写清怎样算做完，随进度推进，做完写上做了什么、怎么验，再标完成或交给人验收，不做的写上原因关掉；登记 relay 时一起装上 |

## 新增插件

1. 在源码仓库的 `plugin/` 中生成可安装产物，或使用独立分发仓库；按实际支持的工具提供 manifest 与使用说明
2. 在 `.claude-plugin/marketplace.json` 的 `plugins` 数组中登记，发布条目固定版本 `ref` 与对应 commit `sha`
3. 提交并推送 marketplace 仓库
4. 用户执行 `/plugin marketplace update` 即可发现新插件

## Codex / Gemini 用户

Codex 也支持 marketplace，可从插件目录安装支持 Codex 的插件；具体命令见该插件的安装说明。Gemini 用户按各插件说明使用，不假定所有插件均支持 Gemini。
