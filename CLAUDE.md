# AI 短剧生成系统

这是一个基于 Claude Code 的 AI 短剧生成系统，使用 Markdown 文件管理所有内容。

## 快速开始

```bash
# 进入项目目录
cd ai-drama

# 创建新项目（主题 + 集数）
/outline 都市悬疑 3

# 按工作流程依次执行
/characters my-project
/script 1 my-project
/scenes 1 my-project
/storyboard 1 my-project
/prompts 1 my-project
/generate character 林晓 my-project
```

## 工作流程

```
/outline → /characters → /script → /scenes → /storyboard → /prompts → /generate
```

| 步骤 | 命令 | 说明 | 输出 |
|------|------|------|------|
| 1 | `/outline <主题> [集数]` | 生成大纲 | `outline.md` |
| 2 | `/characters [项目名]` | 提取角色 | `characters.md` |
| 3 | `/script <集数> [项目名]` | 扩写剧本 | `ep{nn}/script.md` |
| 4 | `/scenes <集数> [项目名]` | 提取场景 | `ep{nn}/scenes.md` |
| 5 | `/storyboard <集数> [项目名]` | 拆解分镜 | `ep{nn}/storyboard.md` |
| 6 | `/prompts <集数> [项目名]` | 生成帧提示词 | 更新 `storyboard.md` |
| 7 | `/generate ...` | 生成图片 | `assets/` |

## 生成命令

```bash
# 生成角色图
/generate character <角色名> [项目名]

# 生成场景背景
/generate scene <集数> <场景ID> [项目名]

# 生成镜头帧图（first/key/last）
/generate frame <集数> <镜头号> <帧类型> [项目名]

# 批量生成某集所有帧
/generate batch <集数> <帧类型> [项目名]
```

## 项目结构

```
projects/
└── {project-name}/
    ├── meta.md              # 项目元信息
    ├── outline.md           # 大纲
    ├── characters.md        # 角色设定
    ├── assets/
    │   └── characters/      # 角色图
    └── episodes/
        └── ep01/
            ├── script.md    # 剧本
            ├── scenes.md    # 场景列表
            ├── storyboard.md # 分镜表
            └── assets/
                └── images/  # 场景图、帧图
```

## 核心原则

### 分镜拆解
- **一个动作 = 一个镜头**（禁止合并）
- 景别：大远景/远景/中景/近景/特写
- 运镜：固定/推/拉/摇/跟/移
- 时长：4-12秒

### 帧提示词
| 帧类型 | 说明 |
|--------|------|
| 首帧 | 动作前静态状态，不包含运动 |
| 关键帧 | 动作最激烈瞬间，情绪顶点 |
| 尾帧 | 动作结束后的最终状态 |

### 生图要求
1. 包含角色完整外貌描述
2. 包含场景背景描述
3. 使用英文，适合 AI 生图

## 模板文件

`templates/` 目录下包含各类文件的模板：
- `meta.md` - 项目元信息
- `outline.md` - 大纲
- `characters.md` - 角色设定
- `script.md` - 剧本
- `scenes.md` - 场景列表
- `storyboard.md` - 分镜表
