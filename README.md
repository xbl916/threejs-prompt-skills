# Three.js 中文提示词增强

把一句普通创意扩写成可直接用于 Three.js 创作的中文提示词。也可以提交已有的长提示词，保留原有风格和交付要求，只补齐缺失的设计细节。

仓库只有一个技能 [threejs-prompt-enhancer](SKILL.md)。所有规则都在 `SKILL.md` 中，使用 DSH 当前会话的模型。增强提示词无需安装脚本、插件或额外模型服务，也不指定智能体数量。

## 交给 DSH 安装或升级

复制下面这段话到 DSH 聊天框。

> 从 https://github.com/xbl916/threejs-prompt-skills 的 main 分支安装或升级 threejs-prompt-enhancer。读取仓库根目录的 SKILL.md，确认名称为 threejs-prompt-enhancer。定位当前 DSH 实际使用的技能目录，将文件安装为 threejs-prompt-enhancer/SKILL.md。若已有同名技能，先将旧版备份到技能扫描目录外，再更新该文件，保留其他技能与模型设置。检查是否有重名副本覆盖，报告安装路径、来源提交号和备份位置。未确认加载时请明确说明。

手动安装时也可直接下载 [SKILL.md](https://raw.githubusercontent.com/xbl916/threejs-prompt-skills/main/SKILL.md)，放到当前技能目录下的 `threejs-prompt-enhancer/` 中。仓库名与技能调用名不同。安装后新开会话测试。

## 使用示例

**只要提示词**

```text
/threejs-prompt-enhancer 做一个秋天森林里的水车小屋，可以自由旋转观看。
```

默认返回一份中文创作提示词。可以关注它如何安排溪流与小屋的位置、水轮叶片的构造、湿木与干木的反光差异，以及水流带动水轮时的飞溅。

**增强后直接制作**

```text
/threejs-prompt-enhancer 做一座傍晚的山顶天文台，风很大，可以旋转近看。先增强提示词，再按增强稿完成制作，交付可离线运行的单个 HTML 文件。
```

**优化已有提示词**

```text
/threejs-prompt-enhancer 保留下面的构图、配色和交付要求，重点深化主体轮廓、植物层次与光影。只输出优化后的完整提示词。

在这里粘贴原始提示词
```

如果只想优化局部，可以明确指定允许改动的范围。制作与浏览器验收取决于当前会话可用的工具。
