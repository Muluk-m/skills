# skills

## [blender-workflow](blender-workflow/SKILL.md)

在第一次正式建模前，让 Codex 检查运行 Blender 的电脑，用简单场景验证保存和渲染，并为当前项目建立资产管理规则和自动性能检查。

### 在 Codex 中使用

1. 把本仓库的 `blender-workflow` 文件夹复制到项目的 `.agents/skills/` 目录下，保留里面的 `SKILL.md`。
2. 在安装了 Blender 的电脑上，用 Codex 打开项目并发送以下指令。

> $blender-workflow 请初始化当前项目，完成测试渲染后停下，等我提供创作需求。

这份 Skill 包含完整的中文提示词。运行时，Codex 会根据项目和设备编写检查程序。若在云端运行，检测结果反映的是云端机器的配置。

## [blender-production](blender-production/SKILL.md)

有了明确的创作需求后，用这个 Skill 开始制作或继续打磨已有工程。每个阶段都要从多个角度实际渲染，按需安排子 Agent 独立审查，修改后再渲染复验。动画和运镜还要检查连续帧。

把 `blender-production` 文件夹复制到项目的 `.agents/skills/` 目录下。可以单独使用，也可以在 `$blender-workflow` 完成初始化后调用。例如：

> $blender-production 制作一间雨夜的街角花店，店内用暖光，街道用冷光。先展示街对面、门口和店内三个视角的试渲染，再根据画面调整材质和灯光。
