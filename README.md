# 编辑图片方法一 · Photo Method One

**附上照片，说一句“方法一”，依次得到三张结果。**

面向支持 Skill 和图片编辑能力的 AI 助手，把重复的人像修图需求整理成可复用工作流。

| 阶段 | 处理内容 | 保留内容 |
| --- | --- | --- |
| 01 降噪修复 | 减少噪点、压缩杂色，温和改善清晰度 | 完整构图、全部人物与道具 |
| 02 去杂人杂物 | 移除其他人物、彩扇等道具，修整遮挡处与手臂边缘 | 主角、服饰首饰、原有外景 |
| 03 专业人像 | 柔和补光、自然调色、适度背景虚化 | 人物神态、服装与可辨认的原场景 |

每一步以前一步结果为输入，每张原图输出三张独立文件。原图与旧版本保留。

## 如何使用

将 `skills/photo-method-one` 文件夹放入你的 AI 助手支持的 skills 目录。安装前先检查同名技能，避免重复安装；不覆盖自定义版本。不同客户端的安装位置以其说明为准。

在 Codex 本地环境中，常见用户技能目录为 `~/.codex/skills/`；也可将技能正文放在外置磁盘，在技能目录建立指向它的链接。新技能若未出现在当前聊天，可在新聊天中使用，或提供 `SKILL.md` 路径让助手读取。

附上照片，输入：

> 方法一

也可明确调用：

> 使用 $photo-method-one 处理这张照片。

如果环境不支持 Skill，可以直接让有图片编辑能力的助手阅读 [工作流](skills/photo-method-one/SKILL.md)。

## 输出命名

```text
照片名_01降噪修复.png
照片名_02去杂人道具.png
照片名_03专业人像版.png
```

多人同等突出时，助手会先确认保留谁。默认保留主角自己的刺绣、项链、耳饰、手镯等装饰。“去背景杂物”保留原场景，不是把背景抠空。

## 能力与费用

这是提示词与执行规则组成的 Skill，不包含图片生成模型、API 密钥或免费额度，也不是单独运行的修图软件。需要宿主提供真实可用的图片编辑工具。默认不新增费用，额度不足时停止并说明，不自动充值、升级或切换付费服务。

AI 可能补绘五官、牙齿、手部、服饰纹理和背景，无法保证身份细节或像素完全一致，不应将补绘称为真实细节还原。每个阶段都应检查结果，再继续下一步。

## 为什么保留三个版本

你可以分别选择轻度修复、清理画面或人像风格，随时回看处理差异，不必只接受最后一个版本。

## 贡献与反馈

欢迎通过 Issues 描述遇到的问题，或提交改进工作流的 Pull Request。请说明图片类型、处理阶段、实际问题和期望结果。分享示例前确认拥有发布权限，避免公开个人照片、隐私或密钥。

如果这套方法帮到了你，欢迎点亮 ⭐ Star，让更多人找到它。

## License

[MIT](LICENSE)。许可证覆盖本仓库的工作流文档与技能文件；不授予第三方模型或用户照片的权利。

---

### English

A reusable three-stage portrait editing skill: denoise → remove distracting people and objects → professional portrait lighting and background blur. One input photo produces three saved stage outputs. Preserve the main subject, clothing, jewelry and original setting. Requires an image-editing-capable AI host; no model or free credits are bundled. AI reconstruction can change details. See [SKILL.md](skills/photo-method-one/SKILL.md).
