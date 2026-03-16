# Image Prompt Reverse Engineering

图片 Prompt 反推技能。上传任意图片，AI 会详细分析图片的所有视觉元素，生成完整的复现 prompt，并基于相同风格、服装和氛围，提供 10 个不同构图、视角和姿势的创意变体 prompt。

## 功能特性

- **全面图片分析**：从 10 个维度详细分析图片的视觉元素
- **完整复现 Prompt**：生成结构化的详细 prompt，可直接用于 AI 图像生成
- **10 个创意变体**：保持核心风格不变，提供不同姿势、构图、视角的变体
- **专业摄影术语**：使用行业标准的专业摄影和图像生成术语
- **多工具兼容**：生成的 prompt 可用于 Midjourney、DALL-E、Stable Diffusion 等主流工具

## 效果展示

以下是通过该技能分析图片并生成 prompt 变体的示例：

### 示例 1

![示例1](assets/ComfyUI_01890_.png)

### 示例 2

![示例2](assets/ComfyUI_01891_.png)

### 示例 3

![示例3](assets/ComfyUI_01892_.png)

### 示例 4

![示例4](assets/ComfyUI_01893_.png)

### 示例 5

![示例5](assets/ComfyUI_01895_.png)

## 使用方法

### 触发方式

上传图片后，使用以下任意表达：
- "反推 prompt"
- "生成 prompt"
- "提取 prompt"
- "分析这张图片"
- "帮我写一个生成这张图的 prompt"

### 输出内容

1. **原始复现 Prompt**（Detailed Image Replication Prompt）
   - 完整的结构化 prompt
   - 可直接用于复现原图

2. **10 个创意变体**（Prompt Variations 1-10）
   - 保持风格、服装、氛围一致
   - 不同姿势、构图、视角
   - 每个都是完整的独立 prompt

## Prompt 结构

每个生成的 prompt 包含以下结构化部分：

| 部分 | 说明 |
|------|------|
| **Subject** | 主体描述（年龄、性别、种族、外貌特征、发型、体型） |
| **Pose** | 姿势描述（身体位置、肢体摆放、头部倾斜、视线方向、表情） |
| **Clothing** | 服装描述（颜色、款式、面料、剪裁、垂坠感） |
| **Accessories** | 配饰列表（眼镜、首饰、道具等） |
| **Environment** | 环境设置（室内/室外、背景元素、表面材质） |
| **Lighting** | 光照细节（方向、质量、色温、高光、阴影） |
| **Camera Settings** | 相机参数（角度、透视、景深、构图、取景） |
| **Color Palette** | 色彩方案（主色调、调色风格、饱和度） |
| **Mood** | 氛围情绪（平静、亲密、活泼、沉思等） |
| **Photographic Style** | 摄影风格（人像、生活、 editorial、抓拍） |

## 变体类型

10 个创意变体涵盖：

| 类型 | 说明 |
|------|------|
| 坐姿变化 | 盘腿、侧坐、跪坐、单膝上等 |
| 站立姿势 | 倚墙、直立、交叉臂等 |
| 躺卧姿势 | 侧卧、仰卧、俯卧等 |
| 视角变化 | 俯视、仰视、平视、鸟瞰等 |
| 构图变化 | 正面、侧面、背面、对角线等 |
| 情绪表达 | 回眸、低头、仰望等 |

## 分析维度

技能从以下 10 个维度全面分析图片：

1. **主体特征**（Subjects）：年龄、性别、种族、发型发色、面部特征、体型、姿势
2. **服装细节**（Clothing）：颜色、款式、面料、图案、配饰
3. **环境设置**（Environment）：室内/室外、背景元素、建筑、家具
4. **光照**（Lighting）：方向、质量、色温、阴影、高光
5. **相机设置**（Camera）：角度、透视、景深、构图、取景
6. **色彩**（Colors）：色调、色彩分级
7. **氛围**（Mood）：情绪、氛围感
8. **文字图形**（Text/Graphics）：可见的文字、标志、图形
9. **空间关系**（Spatial）：元素之间的位置关系
10. **其他细节**（Details）：任何独特的特征

## 支持的 AI 图像生成工具

生成的 prompt 可直接用于：

- Midjourney
- DALL-E 2 / DALL-E 3
- Stable Diffusion
- ComfyUI
- Leonardo AI
- 其他支持文本生成图像的工具

## 项目结构

```
image-prompt-reverse/
├── README.md                    # 项目说明文档
├── SKILL.md                     # Skill 详细说明
├── references/
│   └── prompt-structure-guide.md # Prompt 结构参考指南
└── assets/
    ├── ComfyUI_01890_.png       # 示例图片
    ├── ComfyUI_01891_.png       # 示例图片
    ├── ComfyUI_01892_.png       # 示例图片
    ├── ComfyUI_01893_.png       # 示例图片
    └── ComfyUI_01895_.png       # 示例图片
```

## 质量标准

- **完整性**：每个 prompt 包含所有 10 个结构化部分
- **具体性**：使用具体的颜色、角度、距离，避免模糊描述
- **一致性**：变体之间保持风格统一
- **多样性**：10 个变体有明显的视觉差异
- **可用性**：prompt 可直接用于主流 AI 图像生成工具

## 注意事项

- 生成的 prompt 使用英文（AI 图像生成的行业标准）
- 保持专业的摄影术语
- 变体保持原图的核心美学和氛围
- 每个变体都是独特且可实现的

## 许可证

MIT License

## 贡献

欢迎提交 Issue 和 Pull Request！
