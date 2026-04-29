<p align="center">
  <img src="assets/banner.svg" alt="Hermes Social Media Skills" width="100%"/>
</p>

# Hermes 社媒内容 Skill 套装

专为 Hermes Agent 设计的中文社交媒体内容自动化 skill 集合。4 个 skill 覆盖从声音建模到多平台分发的完整内容流水线。

**适用平台**: 微信公众号、小红书、LinkedIn、Twitter/X、知乎、朋友圈

## Skill 架构

```
voice-builder (声音建模)
    ↓
content-ideation (选题矩阵)
    ↓
social-post-writer (帖子撰写)
    ↓
platform-adapter (多平台分发)
```

每个 skill 独立可用，但串联起来形成完整的 **内容工厂流水线**。

## 可用 Skill

| Skill | 描述 | 触发词 |
|-------|------|--------|
| [voice-builder](skills/voice-builder/) | 通过采访+样本分析建立个人内容声音档案 | 建立我的声音、学习我的写作风格 |
| [content-ideation](skills/content-ideation/) | 支柱×格式矩阵批量生成30+选题 | 想选题、今天写什么、选题矩阵 |
| [social-post-writer](skills/social-post-writer/) | 按声音档案撰写带hook的完整帖子，5种框架 | 写帖子、帮我写一篇、写公众号 |
| [platform-adapter](skills/platform-adapter/) | 一篇源内容→5个平台版本自动适配 | 分发、多平台、一鱼多吃 |

## 快速开始

### 安装

```bash
# 从 skill 市场安装（推荐）
hermes skills install voice-builder
hermes skills install content-ideation
hermes skills install social-post-writer
hermes skills install platform-adapter

# 或从 GitHub 安装
hermes skills tap add dex-factory/hermes-social-skills
hermes skills install voice-builder
```

### 使用流程

```bash
# 1. 首先建立你的声音档案
hermes -s voice-builder

# 2. 生成本周选题
hermes -s content-ideation "给我本周的选题"

# 3. 写一篇帖子
hermes -s voice-builder -s social-post-writer "把选题3写成公众号文章"

# 4. 分发到全平台
hermes -s voice-builder -s platform-adapter "把这篇文章分发到各平台"
```

## 依赖

- **Hermes Agent** v0.11+
- **OrbitOS vault** (用于存储声音档案和内容)
- 部分 skill 使用 `mcp_orbitos_vault_read/write` 工具

## 设计理念

这套 skill 基于 Charlie Hills 的 newsletter → multi-platform 内容模型，针对中文社媒生态做了本地化：

1. **声音优先**: 所有输出必须先读取 voice-profile，确保风格一致
2. **AI味剔除**: 内置中文 AI 味黑名单（"综上所述"、"值得注意的是"等）
3. **平台适配**: 不是简单复制粘贴，而是根据各平台的语言体系重新表达
4. **实战导向**: 每个 skill 都是从真实运营经验中提炼，不是理论推演

## License

MIT
