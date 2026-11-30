# 在编辑器中格式化和检查 Kotlin

## 确认目标文件采用哪套规则

1. 定位文件所在的模块、source set 和构建变体。看仓库说明和 CI 实际调用的格式任务，再查对应任务使用的引擎、版本、样式、文件匹配和排除项。分别核对 `.kt` 和 `.gradle.kts`。同一仓库可以给这两类文件分配不同规则。
2. 从目标文件目录向上查找 `.editorconfig`，到 `root = true` 或文件系统根为止。按路径匹配 section，较近文件覆盖较远文件，同一文件里靠后的匹配项覆盖前面的同名项。在 IDEA 的缩进状态栏可以打开对该文件生效的配置。IDEA 支持的 EditorConfig 项优先，剩余项取项目 code style scheme。其他格式化器按各自支持的键解释配置。[EditorConfig 继承规则](https://editorconfig.org/#file-location) · [IDEA 的 EditorConfig 支持](https://www.jetbrains.com/help/idea/editorconfig.html)
3. 查看已有的 `.idea/codeStyles/Project.xml`、活动 scheme、`.idea/inspectionProfiles/` 和 `gradle.properties` 中的 `kotlin.code.style`。代码样式方案管理排版，检查配置管理检查项及严重性。`kotlin.code.style=official` 可以在项目导入时影响 IDE 样式，CI 格式检查还需要实际存在的任务。仓库已经采用 ktfmt 等独立引擎时，用项目指定版本和模式写回。比如启用 ktfmt 的 IDEA 插件会接管 Reformat Code，两种引擎的换行可以不同。[Kotlin 样式迁移](https://kotlinlang.org/docs/code-style-migration-guide.html) · [ktfmt 的 IDE 集成](https://github.com/Kotlin/ktfmt#intellij-android-studio-and-other-jetbrains-ides)
4. 没有项目约定时，采用 Kotlin 官方预设。需要在 IDE 中设置时，打开 **Settings / Preferences → Editor → Code Style → Kotlin → Set from… → Kotlin style guide**。要看自动格式检查，可在 **Editor → Inspections → General** 查找 **Incorrect formatting**。普通功能修改沿用现有项目设置。只有任务涉及统一工具配置时，才保存共享设置的改动。[Kotlin 的 IDE 设置](https://kotlinlang.org/docs/coding-conventions.html#configure-style-in-ide)

## Android Studio / IntelliJ IDEA 操作

| 目的 | 操作与范围 |
| --- | --- |
| 格式化 | 在编辑器内先选中本次修改的完整声明或代码块，执行 **Code → Reformat Code**。没有选区会处理整份文件。新文件可以整份格式化。Windows/Linux 默认 `Ctrl+Alt+L`，macOS 默认 `⌘⌥L`。 |
| 管理导入 | 对本次涉及的文件执行 **Code → Optimize Imports**。Windows/Linux 默认 `Ctrl+Alt+O`，macOS 默认 `⌃⌥O`。导入整理影响文件的 import 区。检查同名符号、扩展函数和别名解析，确认保留预期包与实现。通配符和排序遵循仓库有效规则。 |
| 运行检查 | 等项目同步和索引完成，执行 **Code → Inspect Code…**，选本次文件、适当模块或未提交文件，选项目 inspection profile。需要定位单类问题时可搜索 **Run Inspection by Name**。打开结果中的具体描述并查看 quick-fix 的改动。快捷键映射不同可用 **Find Action** 搜索动作名。 |
| 保存时处理 | 项目已采用保存时格式化时，到 **Tools → Actions on Save** 核对范围。有版本控制时可选 **Changed lines**。若同一文件还有用户未提交的工作，这个范围也包括其修改，应优先选中自己编辑的片段。 |

格式化对话框里的 **Rearrange entries** 会调整声明顺序，**Code cleanup** 会批量应用 inspection 快修。普通排版只选需要的动作。检查变更前后的差异，特别留意导入、字面量、可见性和签名。保留其他人未提交的工作。若设置提供范围过滤，依项目排除生成代码和受其他工具管理的文件。[重排和格式化范围](https://www.jetbrains.com/help/idea/reformat-and-rearrange-code.html) · [Android Studio 快捷键](https://developer.android.com/studio/intro/keyboard-shortcuts) · [选择检查范围与配置](https://www.jetbrains.com/help/idea/running-inspections.html)

## AI 获取真实编辑器结果

- **Android Studio 已打开目标工程**。安装的 Android CLI 支持下列命令、Android Studio 为 Quail 2 或更高版本时，先执行 `android studio check`，选择目标工程并等待就绪。然后在工程根运行下例，替换工程名和文件路径。有多个实例时可加 `--pid`。逐份检查修改过的文件，读取返回的告警、位置和严重性。这个操作调用运行中的 IDE 分析文件。Android 模块的 Gradle lint 仍按实际变体运行。[Android CLI 文件分析](https://developer.android.com/tools/agents/android-cli/commands/studio_analyze-file)

  ```sh
  android studio check
  android studio analyze-file --project=MyApp app/src/main/kotlin/example/Greeting.kt
  ```

- **IntelliJ 已连接 IDE 工具**。使用当前连接实际提供的工具并指定项目路径。可用 `get_file_problems` 时传仓库相对文件路径和 `errorsOnly=false` 以获取告警。若连接提供批量 `lint_files`，检查有无超时、跳过或结果截断。`reformat_file` 会写回整份文件，适合本次可整份格式化的新文件。处理旧文件的小改动时优先使用编辑器选区或项目的范围格式化入口。[IntelliJ MCP 工具与参数](https://www.jetbrains.com/help/idea/mcp-server.html)
- **只有命令行且装有 IntelliJ**。先用项目已有的格式任务。若需要验证 IDEA 原生结果，且没有运行中的 IDEA 实例，可用其随附的 CLI。macOS 安装内的 `Contents/bin/format.sh -d <目标文件>` 会在内存中校验，格式不符时返回非零。去掉 `-d` 可写回。需要显式选 scheme 时传 `-s <项目代码样式 XML>`。确认输出确实处理了文件。如未找到代码样式，工具可能跳过文件。批量检查可用 `Contents/bin/inspect.sh <工程路径> <检查配置XML> <结果目录> -changes`，需要正确的项目 SDK。读取结果目录中的报告。IDE 正在使用时改用已启动实例。其他平台的启动方式按安装版本文档选择。[IDEA 命令行格式化](https://www.jetbrains.com/help/idea/command-line-formatter.html) · [IDEA 命令行检查](https://www.jetbrains.com/help/idea/command-line-code-inspector.html)
- **VS Code 或其他支持 LSP 的编辑器**。使用工程已有的 Kotlin 语言服务器，确认项目导入成功，再执行 **Format Selection / Format Document**、**Organize Imports** 并读取诊断。JetBrains 官方 Kotlin Language Server 支持这些能力，当前 Android Gradle Plugin 支持仍属实验性，KMP 支持仍在开发。在这两类工程中用相应模块的构建任务核实，必要时用 Android Studio / IDEA 交叉检查。[Kotlin Language Server](https://kotlinlang.org/docs/kotlin-lsp.html)
- **没有可访问的 IDE 或语言服务器**。依项目实际格式化器、静态分析器与编译器运行检查。如果只有编译器，就按有效规则手工复核排版。交付时写明执行的工具、目标范围和未运行的 IDE 检查。

## 编辑器与 CI 不一致时

先对照同一文件、同一变体、同一版本和相同配置。例如编辑器把导入合成 `*`，CI 对变更文件报通配导入时，查 Kotlin 的 Imports 设置、适用的 EditorConfig 片段和 CI 格式化器，再用仓库指定引擎只处理目标文件并复检。若涉及可见性、返回类型、继承或重载解析，核对源码和 API 契约，再应用能保持语义的提示。记录仍可复现的分歧及其来源，避免两个格式化器反复改写同一段代码。
