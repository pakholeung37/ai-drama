为分镜表中的每个镜头生成首帧、关键帧、尾帧的 AI 生图提示词。

## 参数解析

用户输入: $ARGUMENTS

- 第一个参数为集数（必需）
- 第二个参数为项目名称（可选）

## 执行任务

1. **读取文件**：
   - `projects/{project-name}/episodes/ep{nn}/storyboard.md`
   - `projects/{project-name}/characters.md`
   - `projects/{project-name}/episodes/ep{nn}/scenes.md`

2. **生成帧提示词**：为每个镜头生成三帧 prompt

---

**帧类型说明**：

- **首帧（First Frame）**：动作发生**之前**的静态状态
  - 不包含任何动作或运动
  - 描述角色的初始姿态、位置和表情
  - 包含场景氛围和环境细节

- **关键帧（Key Frame）**：动作**最激烈**的瞬间
  - 捕捉情绪表达的顶点
  - 强调动态张力
  - 可包含动作模糊或动态效果

- **尾帧（Last Frame）**：动作**结束后**的最终状态
  - 展示动作的结果
  - 描述角色完成动作后的姿态和表情
  - 强调动作后的情绪状态

**Prompt 生成要求**：

1. **必须包含角色完整外貌描述**（从 characters.md 复制）
2. **必须包含场景背景描述**（从 scenes.md 获取）
3. **使用英文**，适合 AI 生图模型

**Prompt 格式**：
```
{scene background}, {character appearance}, {pose/action}, {expression}, {lighting}, {atmosphere}, {shot type}, {camera angle}, high quality, detailed
```

**更新 storyboard.md**，在每个镜头的"帧提示词"部分填入：

```markdown
### 帧提示词

- **首帧**: `{英文prompt - 动作前静态}`
- **关键帧**: `{英文prompt - 动作高潮}`
- **尾帧**: `{英文prompt - 动作结束}`
```

3. **更新状态**：将 storyboard.md 的 status 改为 `prompts_ready`

4. **完成提示**：告知用户可以执行以下生成命令：
   - `/generate character {角色名} {项目名}` - 生成角色图
   - `/generate scene {集数} {scene_id} {项目名}` - 生成场景图
   - `/generate frame {集数} {镜头号} first|key|last {项目名}` - 生成帧图
