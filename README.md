# wechat-to-ima

微信内容智能归档助手 WorkBuddy Skill —— 微信文件助手 → IMA 知识库，一键归档。

## 功能

- **URL 归档**：公众号文章链接、网页链接批量导入到 IMA 知识库
- **笔记创建**：文本摘录、金句自动创建 IMA 笔记并关联知识库
- **文件上传**：PDF/Word/PPT 等文件上传到知识库对应文件夹
- **图片上传**：图片文件上传到知识库
- **聊天记录提炼**：AI 提炼群聊/私聊关键信息，生成结构化笔记

## 适用场景

微信公众号文章收藏太多、微信文件助手堆积大量资料，需要系统化归档到 IMA 知识库时使用。

## 工作流程

```
用户输入（URL/文件/文本/聊天记录）
    ↓
Phase 1: 解析输入，识别内容类型
    ↓
Phase 2: AI 智能分类，匹配知识库和文件夹
    ↓
Phase 3: 执行归档（URL导入/创建笔记/上传文件/提炼要点）
    ↓
Phase 4: 汇报结果
```

## 依赖

- [ima-skill](https://github.com/whb786200/file-organizer)：IMA API 底层接口
- IMA 凭证：`~/.config/ima/client_id` + `~/.config/ima/api_key`

## 使用方法

1. 将 `SKILL.md` 放入 `~/.workbuddy/skills/wechat-to-ima/` 目录
2. 配置 IMA 凭证（参考 ima-skill 文档）
3. 在 WorkBuddy 中使用自然语言指令：
   - "把这些链接归档到知识库"
   - "整理微信文件助手"
   - "把这篇公众号文章存到建筑行业知识库"
   - "快速归档"（跳过确认，直接执行）

## 与其他 Skill 的关系

```
┌─────────────────────────────────────────────┐
│           知识管理闭环                        │
│                                             │
│  微信收藏 ──→ wechat-to-ima ──→ IMA知识库   │
│                                      │      │
│  本地文件 ──→ file-organizer ──→ IMA知识库   │
│                                      │      │
│  IMA知识库 ──→ wechat-publisher ──→ 公众号   │
└─────────────────────────────────────────────┘
```

## 相关仓库

| 仓库 | 说明 |
|------|------|
| [wechat-publisher](https://github.com/whb786200/wechat-publisher) | IMA知识库 → 公众号发布 |
| [file-organizer](https://github.com/whb786200/file-organizer) | 本地文件 → IMA知识库 |

## 作者

工程人的智库 —— 一个30年工程老兵的AI工具探索

## License

MIT
