从剧本中提取所有唯一的场景背景。

## 参数解析

用户输入: $ARGUMENTS

- 第一个参数为集数（必需）
- 第二个参数为项目名称（可选）

## 执行任务

1. **读取文件**：
   - `projects/{project-name}/episodes/ep{nn}/script.md`

2. **提取场景**：使用以下 Prompt

---

**任务**：从剧本中提取所有唯一的场景背景

**要求**：
1. 识别剧本中所有不同的场景（地点+时间组合）
2. 为每个场景生成详细的**英文**图片生成提示词
3. **重要**：场景描述必须是**纯背景**，不能包含人物、角色、动作
4. Prompt 要求：
   - 必须使用**英文**
   - 详细描述场景、时间、氛围、风格
   - 必须明确说明 "no people, no characters, empty scene"
   - 要符合剧本的题材和氛围

**生图 Prompt 格式**：
```
{location description}, {time of day}, {lighting}, {atmosphere}, {style}, no people, no characters, empty scene, background only, high quality
```

**输出格式**（保存到 episodes/ep{nn}/scenes.md）：

```markdown
---
episode: {集数}
count: {场景数量}
status: completed
updated: {今天日期}
---

# 场景列表

## scene_01: {地点简称}

- **地点**: {详细地点描述}
- **时间**: {时间段}
- **氛围**: {光线、色调、声音}
- **生图Prompt**: `{英文prompt}`
- **场景图**: <!-- 待生成 -->

---

## scene_02: {地点简称}
...
```

3. **完成提示**：告知用户下一步执行 `/storyboard {集数} {项目名}`
