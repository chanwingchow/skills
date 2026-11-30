# Gradle 验证与 Android 项目风格

## 1. 找到当前代码实际使用的工具

从构建根目录读 CI 工作流、项目脚本、Gradle 构建文件、版本目录、约定插件（常见于 `build-logic/`、`buildSrc/`）和目标文件适用的 `.editorconfig`。确认目标模块、source set、构建变体、格式化引擎，以及 lint、detekt 的配置和基线。Kotlin 文件可能在 `src/main/java/`。`commonMain`、`androidMain`、`androidTest` 及 Gradle 的 `.kts` 也可能分别受不同任务管理。

下面以类 Unix 系统和模块 `:app` 为例。在 Windows 使用 `gradlew.bat`。先列出项目和任务，再用真实模块路径和变体名替换示例。仓库已有包装脚本或特定构建参数时，复用 CI 调用。对于 Maven 等其他构建系统，按对应包装器和仓库命令执行。[Gradle 命令行](https://docs.gradle.org/current/userguide/command_line_interface.html) · [Kotlin 代码质量工具](https://kotlinlang.org/docs/jvm-code-analysis.html)

```sh
./gradlew projects
./gradlew :app:tasks --all
```

| 看见的配置 | 能验证什么 | 常见入口，以实际任务为准 |
| --- | --- | --- |
| `org.jlleitschuh.gradle.ktlint` | ktlint 对 Kotlin 源码、脚本的风格规则 | `:app:ktlintCheck` 检查，`:app:ktlintFormat` 尝试修复，也可选列出的源集任务 |
| `com.diffplug.spotless` | 按 `kotlin`、`kotlinGradle` 等配置的步骤与目标文件执行，可使用 ktlint 或 ktfmt | `:app:spotlessCheck`、`:app:spotlessApply`，或构建中定义的根项目任务 |
| detekt 插件及规则配置 | Kotlin 代码异味、复杂度、潜在缺陷和项目规则 | `:app:detekt` 或 CI 选定的源集、变体任务。需要类型信息的规则要用具备类型解析的任务 |
| Android Gradle Plugin | Android API 兼容性、资源、正确性、性能、可访问性等问题 | `:app:lintDebug`、`:app:lintRelease` 等真实变体任务 |

同名的 `lint` 可能来自不同插件，应核对任务说明与报告。IDE 的 Kotlin 检查、Android lint、ktlint 各有覆盖范围。仅当某项工具确实在该项目启用时，才给出该项的验证结果。[ktlint Gradle 插件任务](https://github.com/JLLeitschuh/ktlint-gradle#tasks-added) · [Spotless Gradle 插件](https://github.com/diffplug/spotless/blob/main/plugin-gradle/README.md) · [detekt Gradle 插件](https://detekt.dev/docs/gettingstarted/gradle/) · [Android lint](https://developer.android.com/studio/write/lint)

## 2. 对本次改动执行格式化并复查

1. 先看工作树、暂存区和待处理文件，保留用户已有改动。优先选项目锁定的引擎、规则与版本。若 Spotless 已调用 ktlint 或 ktfmt，编辑器也应与该配置对齐。使用两套不同规则轮流改写会产生来回变化的 diff。
2. 选择能覆盖本次文件的最小范围。ktlint Gradle 的模块级 format 可能改写该模块所有源集和脚本。若仓库使用固定版本的独立 ktlint CLI 及对应规则，可先运行 `ktlint --format path/to/File.kt`，再运行 `ktlint path/to/File.kt`。若 CLI 缺少项目自定义规则，回到仓库任务。[ktlint CLI](https://ktlint.github.io/ktlint/latest/install/cli/)
3. Spotless 可用仓库已有的单文件入口。支持 IDE hook 的版本可用下列命令。路径取目标文件的绝对路径。该模式只处理 Spotless 已纳入的文件，并会禁用 `spotlessCheck`。检查时单独运行第二条命令。[Spotless 的文件范围与 IDE hook](https://github.com/diffplug/spotless/blob/main/plugin-gradle/README.md#can-i-apply-spotless-to-specific-files)

   ```sh
   ./gradlew :app:spotlessApply '-PspotlessIdeHook=/absolute/path/to/File.kt'
   ./gradlew :app:spotlessCheck
   ```

4. 项目若只提供会改写大量无关文件的格式化任务，先运行 check，按照报告对目标文件做局部修正，再跑同一 check。需要手工处理的规则（例如命名或涉及类型的修改）先检查调用方。最后复核 diff，确认未意外改变文件、导入绑定、API 或行为。已有用户修改不能用整文件回退来清理。
5. 若项目使用 Android lint、detekt 或测试，再分别执行。普通编译或打包成功不能证明 lint 已运行。格式化 check 通过也不能证明编辑器未报告冗余语法。多模块、KMP 或含 flavor 的项目按受影响的源集与 CI 变体验证，记录实际执行的任务和报告路径。

`kotlin.code.style=official` 是 Kotlin IDE 风格设置，ktlint 有独立的 `ktlint_code_style`。ktlint 自 1.0 起默认的 `ktlint_official` 也包含它自己的规则，另外还有旨在贴近 IDEA 和 Android Studio 的 `intellij_idea`、`android_studio` 预设。ktfmt 也有多种风格。若启用了 ktfmt IDE 插件，Reformat Code 会交给它执行。遇到换行、导入或尾逗号来回变化时，先对齐实际引擎和预设，再检查文件级覆盖项。[Kotlin IDE 代码风格](https://kotlinlang.org/docs/code-style-migration-guide.html) · [ktlint 预设](https://ktlint.github.io/ktlint/latest/rules/code-styles/) · [ktfmt](https://github.com/Kotlin/ktfmt)

## 3. 阅读 Android lint 和 detekt 报告

- 在 Android Gradle 项目用 Gradle wrapper 调用 Android lint。默认 `lint` 通常只检查默认变体。改到发布专用源集、特定 flavor 或不同变体资源时，运行例如 `:app:lintRelease` 或任务表列出的相应变体任务。报告位置使用控制台实际路径。Gradle 项目勿改用 Android SDK 的独立 `lint` 可执行文件。[Android lint 命令与变体](https://developer.android.com/studio/write/lint#commandline)
- 复核 `android { lint { … } }`、`lint.xml`、项目自定义 lint 规则，并看 HTML/XML/SARIF 等已配置报告中的 rule ID、文件和行号。即使进程成功也要阅读与改动相关的 warning，构建是否失败受严重性设置影响。detekt 同样按仓库配置阅读报告。如果规则依赖类型信息，单独运行默认 `detekt` 可能覆盖不足，应按插件和项目支持的任务选择 `detektMain`、`detektDebug` 或已有自定义分析任务。普通分析前检查是否已启用自动更正。[Android lint 配置](https://developer.android.com/studio/write/lint) · [detekt 的任务与类型解析](https://detekt.dev/docs/gettingstarted/gradle/)
- 既有基线按其配置使用。Android lint 批量检查会过滤基线条目，而编辑器后台仍可能显示相同位置的警告。detekt 可以按源集或变体使用不同基线。修正本次引入的问题，必要时用同配置的基线版本或 CI 报告核实归属。不能确认是否旧问题时明确说明。不要用重建基线、降低严重级别或批量 suppress 来让本次结果变绿。[Android lint 基线](https://developer.android.com/studio/write/lint#snapshot) · [detekt 基线](https://detekt.dev/docs/introduction/baseline/)

## 4. 项目采用 Google Android Style 时

Android Studio 可以用于任何 Kotlin 项目。在项目约定、格式化预设或 CI 明确采用 Google Android Style 时，按下表处理。未指定风格时，按 Kotlin 通用约定及当前编辑器对目标文件生效的设置处理。

| 项目中容易出现分歧的写法 | 采用 Google Android Style 的处理 |
| --- | --- |
| 行宽 | 通常以 100 个字符换行。包和导入声明、无法合理拆分的内容（如长 URL）、注释里要整体复制的命令可例外。 |
| 导入与文件结构 | 源文件使用 UTF-8 和空格缩进。所有导入按 ASCII 排序，合成一组，使用显式导入。文件依次为可选版权头、文件注解、包、导入、顶层声明，各段之间一个空行。 |
| 包与文件名 | 多词包片段用全小写拼接。Kotlin 通用约定也允许必要时用驼峰。Google 对多个顶层声明优先采用能概括内容的 PascalCase 文件名，复数文件名也允许 lowerCamelCase。 |
| 缩写与常量 | Google 的驼峰拆词把缩写作为普通词，如 `newCustomerId`。Kotlin 通用指南对两个字母的缩写推荐保留大写，如 `IOStream`。Google 风格下，作为常量的标量要写 `const`。 |
| 控制流与换行 | 单行的简单 `if`、`when` 分支可按指南省略花括号。跨行的 `if/else` 表达式使用花括号。`for`、`while`、`do` 也使用花括号。调用链及成员引用在 `.`、`?.`、`::` 前换行，一般运算符在其后换行。Google 风格让 lambda 箭头跟随参数列表。 |
| 测试方法名 | Google Android 风格避免名称带空格，可用驼峰或下划线分隔测试场景。Kotlin 通用约定允许测试专用的反引号空格名，但在 Android 设备运行此类方法需要 API 30 或更高。本地 JVM 测试和设备测试应区分。 |
| KDoc | Google 风格要求公开类型及其中的公开或受保护成员有文档，允许简单自明的成员和继承已有文档的覆写省略。项目采用此风格时按其要求检查应用代码。 |
| Compose 命名 | 返回 `Unit` 的 `@Composable` 以 PascalCase 名词或名词短语命名，例如 `ProfileCard`。返回值的 composable 用普通函数风格，例如 `rememberProfileState`。 |

具体条文与适用范围见 [Kotlin 编码约定](https://kotlinlang.org/docs/coding-conventions.html)、[Google Android Kotlin Style](https://developer.android.com/kotlin/style-guide) 和 [Compose API 指南](https://developer.android.com/develop/ui/compose/api-guidelines)。
