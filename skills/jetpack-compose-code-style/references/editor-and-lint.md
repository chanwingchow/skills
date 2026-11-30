# 在编辑器和构建中验证 Compose

## 找到项目已有的入口

1. 确认目标模块、源集、构建变体和 CI 实际执行的命令。读取适用于改动路径的 `.editorconfig`、项目共享的 `.idea/codeStyles`、Gradle 配置和约定插件、版本目录、`lint.xml`、lint baseline，以及已配置的 ktlint、Spotless、ktfmt 或 detekt。嵌套目录可能覆盖上层格式规则。[EditorConfig](https://www.jetbrains.com/help/idea/editorconfig.html) · [Android Lint 配置](https://developer.android.com/studio/write/lint)
2. 对 Gradle 项目，从仓库根目录使用随项目提交的 wrapper。下例假定模块名为 `:app`，先用第一条找出实际模块，再替换第二条中的路径。Windows PowerShell 使用 `.\gradlew.bat`。[Gradle 命令行](https://docs.gradle.org/current/userguide/command_line_interface.html)

```sh
./gradlew projects
./gradlew :app:tasks --all
```

仓库固定了格式化器时，使改动通过相同版本、相同参数的检查。IDE 的普通格式化器与 ktfmt、不同模式的 ktlint 可能产生不同换行。在 VS Code 等其他编辑器启用可用的 EditorConfig 支持，保存后执行仓库命令验收。[Kotlin 官方 IDE 配置](https://kotlinlang.org/docs/coding-conventions.html#configure-style-in-ide) · [ktfmt](https://github.com/Kotlin/ktfmt) · [ktlint](https://github.com/ktlint/ktlint)

## 在 Android Studio 或 IntelliJ IDEA 中操作

| 目标 | 操作 |
| --- | --- |
| 查看生效的 Kotlin 风格 | 打开 **Settings → Editor → Code Style → Kotlin**，检查 Project scheme 与当前文件生效的 EditorConfig。缺少项目约定并希望采用 Kotlin 官方预设时，选 **Set from… → Kotlin style guide**。按需启用 **Editor → Inspections → General → Incorrect formatting**。[Kotlin 官方配置](https://kotlinlang.org/docs/coding-conventions.html#configure-style-in-ide) |
| 格式化本次代码 | 选中改动片段执行 **Code → Reformat Code**。未选中时会处理当前文件。版本支持时，可在格式化对话框选择 VCS 改动行。默认快捷键为 macOS `⌘⌥L`，Windows/Linux `Ctrl+Alt+L`。自定义键位按动作名查找。[Android Studio 快捷键](https://developer.android.com/studio/intro/keyboard-shortcuts) · [IDE 格式化范围](https://www.jetbrains.com/help/idea/reformat-and-rearrange-code.html) |
| 整理导入 | 对本次改动文件执行 **Code → Optimize Imports**，清理未使用导入并按项目规则排序。默认快捷键为 macOS `⌃⌥O`，Windows/Linux `Ctrl+Alt+O`。检查同名的 Material 2/3 或平台扩展导入是否符合模块依赖。[Android Studio 快捷键](https://developer.android.com/studio/intro/keyboard-shortcuts) · [导入优化](https://www.jetbrains.com/help/idea/creating-and-optimizing-imports.html) |
| 读取真实诊断 | 让 IDE 同步目标工程，选择对应 Build Variant。运行 **Code → Inspect Code**，选本次文件或模块及项目 inspection profile，查看结果中的来源、说明和修复。Studio 汇集 Android Lint 与 IntelliJ/Kotlin inspections，IDE 即时提示与 Gradle 报告分别记录。反复编辑时，可在个人 **Tools → Actions on Save** 配置格式化和导入范围。[Android Lint 与 IDE inspections](https://developer.android.com/studio/write/lint) · [保存动作](https://www.jetbrains.com/help/idea/saving-and-reverting-changes.html) |
| 核对可视行为 | 布局、字号或语义有变化时，用 `@Preview` 提供可重现的输入，按工作场景检查暗色、大字体、窄/宽窗口。Studio 支持时启用 Preview 的 **UI Check** 看对比度、尺寸适配等提示，用 Layout Inspector 检查运行中的层级、semantics 和重组现象。交互或无障碍行为另用设备或对应测试验证。[Compose Preview](https://developer.android.com/develop/ui/compose/tooling/previews) · [Compose 调试工具](https://developer.android.com/develop/ui/compose/tooling/debug) |

## 终端与 CI

根据已发现的任务选择下表中的命令。用真实模块和变体替换示例中的 `:app` 和 `Debug`。插件也可能只在根构建或约定模块提供入口。

| 项目里存在的工具 | 运行与判断 |
| --- | --- |
| Spotless | 用 `./gradlew :app:spotlessCheck` 检查配置的格式器。支持 IDE hook 的版本可对单文件执行 `./gradlew :app:spotlessApply "-PspotlessIdeHook=$PWD/app/src/main/java/example/Feed.kt"`，从仓库根目录运行并替换示例文件。然后另起命令运行不带该属性的 `spotlessCheck`，因为 IDE hook 模式会禁用检查任务。核对目标文件在插件的 target 内。[Spotless Gradle 插件](https://github.com/diffplug/spotless/blob/main/plugin-gradle/README.md) · [IDE hook](https://github.com/diffplug/spotless/blob/main/plugin-gradle/IDE_HOOK.md) |
| ktlint 或 ktfmt | 使用仓库固定的脚本、CLI 或 Gradle 插件。如果使用 `org.jlleitschuh.gradle.ktlint`，常见检查为 `./gradlew :app:ktlintCheck`。`ktlintFormat` 是写入任务，先确认范围。若项目只通过 Spotless 接入 ktfmt/ktlint，使用其 Spotless 任务。对未接入这些工具的项目，可用 IDE 的 Kotlin 格式化器。[ktlint Gradle 插件](https://github.com/JLLeitschuh/ktlint-gradle) · [ktfmt](https://github.com/Kotlin/ktfmt) |
| 只有 IntelliJ 格式化器 | 能操作 IDE 时直接处理选区或文件。已有 IntelliJ 命令行格式工具时，按该版本的帮助用单文件路径运行。例如 macOS 上安装了 IntelliJ IDEA 且项目有共享方案时，用 `"/Applications/IntelliJ IDEA.app/Contents/bin/format.sh" -d -s .idea/codeStyles/Project.xml app/src/main/java/example/Feed.kt` 检查，去掉 `-d` 写入。先确认实际加载了 Kotlin 支持与项目风格，日志表明文件已处理。JetBrains 的独立格式化器需要独立 IDE 实例，遇到同一 IDE 已打开时可在当前实例执行。Android Studio 下先确认对应启动器实际支持该命令。[JetBrains 命令行格式化器](https://www.jetbrains.com/help/idea/command-line-formatter.html) |
| detekt | 选择 `./gradlew :app:detekt` 或项目为对应变体/源集准备的检查。detekt 做静态分析，附加的格式规则按项目实际插件启用。遇到 `FunctionNaming` 提示，先检查返回类型和 Compose 约定。返回 `Unit` 的 UI 函数可合法使用大写名词。若团队在做规则配置，查看该版本对 `Composable`、`Preview` 的定向配置建议。[detekt Gradle 插件](https://detekt.dev/docs/gettingstarted/gradle/) · [detekt 的 Compose 配置](https://detekt.dev/docs/introduction/compose/) |
| Android Lint 及 Compose 检查 | 对 Android 模块运行 `./gradlew :app:lintDebug`。涉及其他 flavor、release 专属代码或 CI 变体时，用实际的 `lint<Variant>`。一般 `lint` 检查默认变体。从 Gradle 输出打开本次报告，HTML 常见于模块的 `build/reports/lint-results-debug.html`。Compose 依赖随库提供部分检查，版本、AGP/Lint、规则配置会影响可运行的集合。[运行 Android Lint](https://developer.android.com/studio/write/lint) · [Compose Lint 兼容表](https://developer.android.com/develop/ui/compose/tooling/lint) |
| Kotlin/Compose 编译和行为 | 例如运行 `./gradlew :app:compileDebugKotlin` 验证目标源码，相关 JVM 测试用 `./gradlew :app:testDebugUnitTest`，设备已连接并有相关仪器测试时用 `./gradlew :app:connectedDebugAndroidTest` 或 CI 的托管设备任务。源码位于 `androidTest` 或其他目标时，选择能编译该源集并执行对应测试的任务。KMP 的共享改动另查受影响平台的编译/测试入口。[Android 测试任务](https://developer.android.com/studio/test/command-line) · [Compose 编译器配置](https://developer.android.com/develop/ui/compose/setup-compose-dependencies-and-compiler) |

### 用本机 Android Studio 格式化单个 Kotlin 文件

macOS 示例适用于安装包内有 `Contents/bin/format.sh` 的版本。将文件路径改为目标文件，先检查，再按需要写入，最后用同一配置复查。若已有 IDE 实例占用配置，可在已打开的实例里用 **Reformat Code**。如果项目为 CLI 导出了共享 code style XML，三次调用都加上 `-s /实际路径/样式.xml`。只有项目采用 IDE 默认风格时才加 `-allowDefaults`。核对输出确实处理了目标 Kotlin 文件；扫描数为零时仍须查明原因。[JetBrains 命令行格式化器](https://www.jetbrains.com/help/idea/command-line-formatter.html)

```sh
formatter="/Applications/Android Studio.app/Contents/bin/format.sh"
kotlin_file="app/src/main/java/example/Feed.kt"
"$formatter" -d "$kotlin_file"
"$formatter" "$kotlin_file"
"$formatter" -d "$kotlin_file"
```

### 从报告定位到代码

| 提示或现象 | 如何处理 |
| --- | --- |
| `UnrememberedMutableState` | 看对象应由谁持有、何时重建。组件局部状态按生命周期使用 `remember`、保存机制，或提升给持有者。同一个状态对象在重组后应继续代表同一份数据。[AndroidX 检查实现](https://github.com/androidx/androidx/blob/androidx-main/compose/runtime/runtime-lint/src/main/java/androidx/compose/runtime/lint/UnrememberedStateDetector.kt) |
| `CoroutineCreationDuringComposition` | 若请求随组合进入或键变化启动，使用带正确键的 `LaunchedEffect`。若工作由点击触发，在事件回调里用已记住的作用域启动，业务操作交由相应状态持有者。[Compose 副作用](https://developer.android.com/develop/ui/compose/side-effects) |
| `ModifierParameter`、`ComposableNaming` | 结合真实声明检查 modifier 的名称、类型、默认值、位置，以及函数的返回类型。调整公开 API 前检查调用方、具名参数和兼容性。诊断仅能发现规则的一部分，例如 modifier 是否真的传给了正确的根节点仍需阅读实现。[AndroidX UI 检查](https://github.com/androidx/androidx/blob/androidx-main/compose/ui/ui-lint/src/main/java/androidx/compose/ui/lint/ModifierParameterDetector.kt) · [Compose API 规范](https://developer.android.com/develop/ui/compose/api-guidelines) |
| IDE 与 CI 结论不同，或 Compose 检查加载失败 | 对照已选变体、inspection profile、AGP/Lint、Android Studio、Compose 依赖、`lint.xml` 与 baseline。编辑时的即时 lint 可显示被批量 baseline 过滤的历史问题。修复或记录加载错误后再报告检查覆盖范围。按目标版本查兼容表。例如官方对 Compose 1.9 指定 AGP/Lint 至少 8.8.2。[Android Lint](https://developer.android.com/studio/write/lint) · [Compose Lint](https://developer.android.com/develop/ui/compose/tooling/lint) |
| 编译器报错或怀疑稳定性影响性能 | Kotlin 2.0+ 的 Compose Compiler Gradle plugin 版本随 Kotlin。旧版本查兼容表。以实际模块编译诊断修复组合上下文、类型等错误。性能问题先用测量定位。需要稳定性证据时，在 release 构建读取编译器报告。稳定性指标适合分析具体问题，不宜设为每次格式化的验收指标。[Compose Compiler 插件](https://developer.android.com/develop/ui/compose/setup-compose-dependencies-and-compiler) · [旧版兼容表](https://developer.android.com/jetpack/androidx/releases/compose-kotlin) · [诊断稳定性](https://developer.android.com/develop/ui/compose/performance/stability/diagnose) |

例如，AndroidX 对主内容槽命名和位置另有 `ComposableLambdaParameterNaming`、`ComposableLambdaParameterPosition` 检查，其实现有默认关闭的版本。判断插槽约定是否满足时，同时审查签名、调用点和本项目启用的规则。[AndroidX 插槽参数检查实现](https://android.googlesource.com/platform/frameworks/support/+/dcaa116fbfda77e64a319e1668056ce3b032469f/compose/runtime/runtime-lint/src/main/java/androidx/compose/runtime/lint/ComposableLambdaParameterDetector.kt)

### 收尾

检查格式化与 quick-fix 的 diff，保留用户已有修改。对新发现的问题先修复根因并重跑原检查。保留仓库既有 baseline 和严重度设置。确有误报时按项目政策说明原因与最小抑制范围。记录实际运行的命令或 IDE 动作、模块/变体、报告中的新增问题和验证结果。任务标记 `SKIPPED` 或 `NO-SOURCE` 时核对目标文件是否纳入。若无法连接 IDE、缺少设备或某项工具无法运行，具体注明哪些检查已完成、哪些待验证。[Android Lint 基线与抑制](https://developer.android.com/studio/write/lint) · [Gradle 任务结果](https://docs.gradle.org/current/userguide/more_about_tasks.html)
