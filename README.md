# xiaohongshu-marker-sketch

一个面向小红书封面与 3:4 信息长图的 AI Skill，用于生成和返修暖白纸张、时尚手写、杂志彩色速写与编辑批注风格的视觉内容。

## 能做什么

- 根据标题、分点文案或参考图规划小红书封面与信息长图
- 控制手写字体、纸张质感、人物速写和彩色回声线的视觉风格
- 校验中文、英文产品名、数字与标点，减少生成图片中的文字错误
- 按坐标局部返修文字或对象，尽量保持其他区域不变
- 使用真实评测场景检查生成、验收和返修流程

## 安装

将仓库复制到支持 Skills 的工具目录，例如：

```text
.agents/skills/xiaohongshu-marker-sketch/
```

确保 `SKILL.md` 与 `references/`、`evals/` 保持当前目录结构。使用时提供标题、正文、参考图和目标类型（封面、信息长图、局部返修或系列延展）。

## 生图模型配置

- **ChatGPT 用户**：优先使用 ChatGPT 内置的图像生成与编辑能力，通常不需要额外配置 API。
- **非 ChatGPT 用户**：使用前请在当前 Agent 或客户端中配置兼容的图像生成模型 API。不要把 API Key 粘贴到聊天、提示词、Skill 文件或公开仓库；应存放在环境变量或平台提供的密钥设置中。
- **最低能力**：首次生成至少需要文生图能力。若要完整执行参考图延展、坐标返修和“仅修改指定区域”，模型还应支持参考图输入、图生图或局部编辑。

如果运行环境没有可用的生图工具，本 Skill 应先提醒用户完成配置，而不是只返回提示词或假装已经生成图片。不同模型对中文文字、风格延续和局部修改的稳定性不同，结果可能与 ChatGPT 内置生图不完全一致。

## 案例展示

| 杂志人物封面 | 信息长图 | 时尚人物速写 |
| --- | --- | --- |
| ![Why Not 杂志人物速写](examples/why-not-editorial-portrait.png) | ![WorkBuddy 省额度方法信息长图](examples/workbuddy-saving-guide.png) | ![刘亦菲时尚人物速写](examples/fashion-portrait-sketch.png) |

## 目录

```text
xiaohongshu-marker-sketch/
├── SKILL.md
├── evals/
│   └── evals.json
├── examples/
│   ├── fashion-portrait-sketch.png
│   ├── why-not-editorial-portrait.png
│   └── workbuddy-saving-guide.png
└── references/
    ├── fashion-handwriting.md
    ├── magazine-color-sketch.md
    └── prompt-template.md
```

## 说明

本仓库提供提示词、执行规范与评测样例，不包含图像生成模型、API Key 或第三方服务凭据。实际出图能力取决于所使用的 AI 工具。
