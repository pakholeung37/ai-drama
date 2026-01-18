使用 MCP 服务生成图片资源。

## 参数解析

用户输入: $ARGUMENTS

解析生成类型和参数：

### 生成角色图
```
character <角色名> [项目名称]
```

### 生成场景背景
```
scene <集数> <场景ID> [项目名称]
```

### 生成镜头帧图
```
frame <集数> <镜头号> <帧类型> [项目名称]
```
帧类型：`first`（首帧）、`key`（关键帧）、`last`（尾帧）

### 批量生成
```
batch <集数> <帧类型> [项目名称]
```

## 执行任务

### 1. 生成角色图

1. 读取 `projects/{project-name}/characters.md`
2. 找到指定角色的 `生图Prompt`
3. 创建目录 `projects/{project-name}/assets/characters/`
4. 调用 MCP 工具 `generate_image`：
   - prompt: 角色的生图 Prompt
   - width: 768
   - height: 1024（竖版人像）
5. 保存图片到 `assets/characters/{角色名}.png`
6. 更新 characters.md 中的角色图链接

### 2. 生成场景背景

1. 读取 `projects/{project-name}/episodes/ep{nn}/scenes.md`
2. 找到指定场景的 `生图Prompt`
3. 创建目录 `projects/{project-name}/episodes/ep{nn}/assets/images/`
4. 调用 MCP 工具 `generate_image`：
   - prompt: 场景的生图 Prompt
   - width: 1024
   - height: 768（横版背景）
5. 保存图片到 `assets/images/{scene_id}.png`
6. 更新 scenes.md 中的场景图链接

### 3. 生成镜头帧图

1. 读取 `projects/{project-name}/episodes/ep{nn}/storyboard.md`
2. 找到指定镜头的帧提示词（首帧/关键帧/尾帧）
3. 创建目录 `projects/{project-name}/episodes/ep{nn}/assets/images/`
4. 调用 MCP 工具 `generate_image`：
   - prompt: 对应帧的 prompt
   - width: 1024
   - height: 768
5. 保存图片到 `assets/images/shot{nnn}_{帧类型}.png`
6. 更新 storyboard.md 中的资源链接

### 4. 批量生成

遍历 storyboard.md 中的所有镜头，为每个镜头生成指定类型的帧图。

---

## MCP 工具调用

使用可用的图片生成 MCP 工具（如 nano banana）：

```
工具: generate_image
参数:
  prompt: {生图提示词}
  width: {宽度}
  height: {高度}
```

如果 MCP 工具不可用，提示用户：
1. 检查 MCP 服务配置
2. 或手动使用 prompt 在其他工具生成图片

---

## 文件保存结构

```
projects/{project-name}/
├── assets/
│   └── characters/
│       └── {角色名}.png
└── episodes/
    └── ep{nn}/
        └── assets/
            └── images/
                ├── scene_01.png
                ├── shot001_first.png
                ├── shot001_key.png
                ├── shot001_last.png
                └── ...
```
