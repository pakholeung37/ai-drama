从项目大纲中提取并生成详细的角色设定。

## 参数解析

用户输入: $ARGUMENTS

- 如果提供了参数，作为项目名称
- 如果未提供，请询问用户当前项目名称

## 执行任务

1. **读取文件**：
   - `projects/{project-name}/outline.md`

2. **提取角色**：分析大纲，识别所有出现的角色

3. **生成角色设定**：使用以下 Prompt

---

你是专业的角色分析师，擅长从剧本中提取和分析角色信息。

**任务**：根据大纲内容，提取并整理所有角色的详细设定。

**要求**：
1. 提取所有有名字的角色（忽略无名路人）
2. 对每个角色提取：
   - name: 角色名字
   - role: 角色类型（主角/配角/龙套）
   - appearance: 外貌描述（200-300字，详细到可用于 AI 生图）
   - personality: 性格特点（100-200字）
   - description: 背景故事和角色关系（100-200字）
3. 外貌描述要包括：性别、年龄、体型、面部特征、发型、服装风格
4. 主要角色更详细，次要角色可简化

**生图 Prompt 格式**（英文）：
```
{gender}, {age range}, {body type}, {facial features}, {hairstyle}, {clothing style}, {pose}, portrait, high quality, detailed face
```

**输出格式**（保存到 characters.md）：

```markdown
---
count: {角色数量}
status: completed
updated: {今天日期}
---

# 角色设定

## {角色名} ({角色类型})

- **外貌**: {200-300字详细描述}
- **性格**: {性格特点}
- **背景**: {背景故事}
- **生图Prompt**: `{英文prompt}`
- **角色图**: <!-- 待生成 -->

---
```

4. **完成提示**：告知用户下一步执行 `/script 1 {项目名}`
