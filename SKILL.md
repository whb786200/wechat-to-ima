---
name: wechat-to-ima
version: 1.0.0
description: >
  微信文件助手内容整理并归档到 IMA 知识库。
  触发词：微信文件助手、文件助手整理、公众号文章归档、聊天记录整理、
  归档到知识库、转发到IMA、整理知识、内容分类、文章收藏归档、
  把文章存到知识库、把链接加到知识库、整理转发内容
---

# wechat-to-ima — 微信内容智能归档助手

将微信文件助手中积累的各类内容（公众号文章链接、普通网页链接、文本摘录、图片、文件、聊天记录摘要）智能分类后，归档到 IMA 知识库的对应文件夹。

## 核心能力

| 内容类型 | 来源 | 处理方式 |
|---------|------|---------|
| 微信公众号文章链接 | 文件助手转发 | `import_urls` → 归入对应知识库文件夹 |
| 普通网页链接 | 文件助手转发 | `import_urls` → 归入对应知识库文件夹 |
| 文本摘录/金句 | 文件助手复制粘贴 | 创建/追加 IMA 笔记 → 关联到知识库 |
| 聊天记录关键点 | 群聊/私聊记录 | AI 提炼要点 → 创建笔记 → 关联到知识库 |
| 文件（PDF/Word/PPT等） | 文件助手文件 | 上传到知识库对应文件夹 |
| 图片 | 文件助手图片 | 上传到知识库图片文件夹 |

## 工作流程

### Phase 0：凭证准备

```bash
IMA_CLIENT_ID="${IMA_OPENAPI_CLIENTID:-$(cat ~/.config/ima/client_id 2>/dev/null)}"
IMA_API_KEY="${IMA_OPENAPI_APIKEY:-$(cat ~/.config/ima/api_key 2>/dev/null)}"
if [ -z "$IMA_CLIENT_ID" ] || [ -z "$IMA_API_KEY" ]; then
  echo "缺少 IMA 凭证，请先配置 Client ID 和 API Key"
  exit 1
fi

ima_api() {
  local path="$1" body="$2"
  curl -s -X POST "https://ima.qq.com/$path" \
    -H "ima-openapi-clientid: $IMA_CLIENT_ID" \
    -H "ima-openapi-apikey: $IMA_API_KEY" \
    -H "Content-Type: application/json" \
    -d "$body"
}
```

### Phase 1：接收并解析用户输入

用户可以用以下任意方式提供内容：
- **直接粘贴**：URL 列表、文本片段、聊天记录截图文字
- **提供文件路径**：本地文件（PDF/Word/图片等）
- **混合内容**：一段包含多种类型的消息（链接+文字+文件名）

**解析规则**：
1. 识别所有 URL（`http://` / `https://` 开头），区分微信文章和普通网页
2. 识别文件路径（本地路径）
3. 剩余部分视为文本内容（摘录/笔记/聊天记录）

### Phase 2：智能内容分类

根据内容特征，对照 `rules/classification.md` 中的分类规则，判断每条内容属于哪个知识库和文件夹。

分类结果示例：
```
📎 公众号链接 × 3  →  建筑行业知识库 / 技术规范
🔗 普通链接 × 1    →  建筑行业知识库 / 行业资讯
📝 文本摘录 × 2    →  工作笔记 → 归档到 建筑行业知识库 / 金句摘录
📄 PDF 文件 × 1    →  建筑行业知识库 / 规范文档
```

**向用户展示分类预览**，确认后再执行归档。

### Phase 3：执行归档

按内容类型调用对应接口：

#### 3a. URL（公众号文章/网页）→ `import_urls`

```bash
# 批量导入，最多 10 个/次
ima_api "openapi/wiki/v1/import_urls" "{
  \"knowledge_base_id\": \"<kb_id>\",
  \"folder_id\": \"<folder_id>\",
  \"urls\": [\"url1\", \"url2\"]
}"
```

#### 3b. 文本内容 → IMA 笔记 → 关联知识库

```bash
# 1. 创建笔记
RESULT=$(ima_api "openapi/note/v1/import_doc" "{
  \"content_format\": 1,
  \"content\": \"# 摘录标题\n\n内容...\"
}")
DOC_ID=$(echo "$RESULT" | python3 -c "import sys,json; print(json.load(sys.stdin)['data']['doc_id'])")

# 2. 关联到知识库
ima_api "openapi/wiki/v1/add_knowledge" "{
  \"media_type\": 11,
  \"note_info\": {\"content_id\": \"$DOC_ID\"},
  \"title\": \"摘录标题\",
  \"knowledge_base_id\": \"<kb_id>\",
  \"folder_id\": \"<folder_id>\"
}"
```

#### 3c. 文件 → 上传到知识库

参照 ima-skill 的 `knowledge-base/SKILL.md` 中「上传文件到知识库」工作流：
`preflight-check` → `create_media` → COS Upload → `add_knowledge`

> 脚本路径：`C:\Users\19586\.workbuddy\skills\ima-skill\knowledge-base\scripts\`

#### 3d. 聊天记录 → AI 提炼 → 笔记

1. 对输入的聊天记录文本，用 AI 提炼关键信息点（决策、结论、行动项、好内容）
2. 生成结构化 Markdown 笔记
3. 按步骤 3b 创建笔记并关联知识库

### Phase 4：汇报结果

```
✅ 归档完成
━━━━━━━━━━━━━━━━━━━━━━━━━
📚 建筑行业知识库 / 技术规范
  ✓ 《结构设计新规要点解读》（公众号文章）
  ✓ 《BIM应用实践指南》（公众号文章）

📚 建筑行业知识库 / 金句摘录
  ✓ "工程安全摘录" 笔记已创建并归档

📚 建筑行业知识库 / 规范文档
  ✓ GB50010-2024.pdf（文件上传）

❌ 失败（1条）
  ✗ https://www.bilibili.com/... — 视频链接不支持，仅支持在 ima 桌面端添加
━━━━━━━━━━━━━━━━━━━━━━━━━
共处理 5 条，成功 4 条，失败 1 条
```

## 快速模式

如果用户说**「快速归档」**或**「不用确认」**，跳过 Phase 2 的预览确认，直接按默认规则执行。

## 注意事项

1. **批量 URL**：`import_urls` 每次最多 10 个，超出时自动分批
2. **重名文件**：调用 `check_repeated_names` 检查，询问用户是否保留两者
3. **未指定知识库**：调用 `get_addable_knowledge_base_list` 展示列表让用户选择
4. **聊天记录隐私**：提炼要点时不保留完整对话，只保留有价值的结论和信息点
5. **图片**：支持上传到知识库（media_type=9），单张最大 30MB

## 关联技能

- `ima-skill`：IMA API 底层接口，本技能调用其脚本和接口规范
- `wechat-article-reader`：可选，用于预览公众号文章摘要后再决定是否归档
