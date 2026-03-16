---
name: image-prompt-reverse
description: 图片prompt反推技能。当用户上传图片并说"反推prompt"、"生成prompt"、"提取prompt"或类似请求时使用。该技能会详细分析图片的所有视觉元素，生成一个完整的复现prompt，并基于相同风格、服装和氛围，提供10个不同构图、视角和姿势的候选prompt变体。
---

# Image Prompt Reverse Engineering

该技能用于从图片反推生成详细的AI图像生成prompt，并提供多个创意变体。

## 工作流程

当用户上传图片并请求"反推prompt"时，按以下步骤执行：

### Step 1: 详细图片分析

使用 `desktop_analyze_image` 工具分析图片，提问内容必须包含以下所有维度：

1. **主体特征** (Subjects)：年龄、性别、种族、发型发色、面部特征、体型、姿势
2. **服装细节** (Clothing)：颜色、款式、面料、图案、配饰
3. **环境设置** (Environment)：室内/室外、背景元素、建筑、家具
4. **光照** (Lighting)：方向、质量、色温、阴影、高光
5. **相机设置** (Camera)：角度、透视、景深、构图、取景
6. **色彩** (Colors)：色调、色彩分级
7. **氛围** (Mood)：情绪、氛围感
8. **文字图形** (Text/Graphics)：可见的文字、标志、图形
9. **空间关系** (Spatial)：元素之间的位置关系
10. **其他细节** (Details)：任何独特的特征

**分析提问模板：**
```
Please provide an extremely detailed description of this image, including:
1) All subjects and their physical characteristics (age, gender, ethnicity, hair color/style, facial features, body type, poses)
2) Complete clothing description (colors, styles, fabrics, patterns, accessories)
3) Environment and setting (indoor/outdoor, background elements, architecture, furniture)
4) Lighting (direction, quality, color temperature, shadows, highlights)
5) Camera settings and photographic style (angle, perspective, depth of field, composition, framing)
6) Colors and color grading
7) Mood and atmosphere
8) Any text, logos, or graphics visible
9) Spatial relationships between elements
10) Any other distinctive details or characteristics
```

### Step 2: 生成原始复现Prompt

基于分析结果，构建完整的复现prompt，必须包含以下结构化部分：

```
**Subject:** [详细的主体描述]

**Pose:** [具体的姿势和动作描述]

**Clothing:** [完整的服装描述]

**Accessories:** [配饰列表]

**Environment:** [环境设置]

**Lighting:** [光照细节]

**Camera Settings:** [相机参数和拍摄角度]

**Color Palette:** [色彩方案]

**Mood:** [氛围和情绪]

**Photographic Style:** [摄影风格]
```

### Step 3: 生成10个创意变体

保持以下元素**不变**：
- 主体的基本特征（年龄、性别、种族、发型、面部特征）
- 服装（颜色、款式、面料）
- 配饰（眼镜、首饰等）
- 整体风格和氛围
- 光照质量和色彩基调

**改变**以下元素创造变体：
- 姿势（坐、站、躺、跪等不同姿态）
- 构图（正面、侧面、背面、对角线等）
- 视角（俯视、仰视、平视、鸟瞰等）
- 相机角度（高角度、低角度、眼平等）
- 空间关系（靠墙、居中、侧倾等）

**10个变体应涵盖：**
1. 不同的坐姿变化（盘腿、侧坐、跪坐等）
2. 站立姿势（倚墙、直立等）
3. 躺卧姿势（侧卧、仰卧等）
4. 不同视角（俯视、仰视、侧面等）
5. 不同情绪表达（回眸、低头、仰望等）

每个变体必须是**完整的独立prompt**，包含所有结构化部分。

### Step 4: 输出格式

输出应包含：

1. **原始复现Prompt**（标题：Detailed Image Replication Prompt）
2. **10个创意变体**（标题：Prompt 1-10，每个都有描述性小标题）

每个prompt都必须：
- 结构完整
- 细节丰富
- 可直接用于AI图像生成
- 用英文撰写（行业标准）

## 质量标准

- **完整性**：每个prompt必须包含所有10个结构化部分
- **具体性**：避免模糊描述，使用具体的颜色、角度、距离等
- **一致性**：变体之间保持风格统一
- **多样性**：10个变体应有明显的视觉差异
- **可用性**：prompt应可直接用于Midjourney、DALL-E、Stable Diffusion等工具

## 注意事项

- 始终用英文生成prompt（AI图像生成的行业标准）
- 保持专业的摄影术语
- 确保每个变体都是独特且可实现的
- 变体之间应有清晰的视觉区别
- 保持原图的核心美学和氛围
