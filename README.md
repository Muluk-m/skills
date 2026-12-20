# skills

## [blender-workflow](blender-workflow/SKILL.md)

在第一次正式建模前，让 Codex 检查运行 Blender 的电脑，用简单场景验证保存和渲染，并为当前项目建立资产管理规则和自动性能检查。

### 在 Codex 中使用

1. 把本仓库的 `blender-workflow` 文件夹复制到项目的 `.agents/skills/` 目录下，保留里面的 `SKILL.md`。
2. 在安装了 Blender 的电脑上，用 Codex 打开项目并发送以下指令。

> $blender-workflow 请初始化当前项目，完成测试渲染后停下，等我提供创作需求。

这份 Skill 包含完整的中文提示词。运行时，Codex 会根据项目和设备编写检查程序。若在云端运行，检测结果反映的是云端机器的配置。
