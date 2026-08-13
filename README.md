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

## 目录

```text
xiaohongshu-marker-sketch/
├── SKILL.md
├── evals/
│   └── evals.json
└── references/
    ├── fashion-handwriting.md
    ├── magazine-color-sketch.md
    └── prompt-template.md
```

## 说明

本仓库提供提示词、执行规范与评测样例，不包含图像生成模型或第三方服务凭据。实际出图能力取决于所使用的 AI 工具。
