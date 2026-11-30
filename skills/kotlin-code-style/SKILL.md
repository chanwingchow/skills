---
name: kotlin-code-style
description: 编写、修改或审查 Kotlin 代码时，按项目的 Kotlin 规范处理命名、排版、惯用写法、可见性和公开 API，并用 Android Studio、IntelliJ IDEA 或仓库已有的 formatter、lint 验证。适用于 Android、JVM、KMP 的 .kt 与相关 .kts 变更。
---

# Kotlin 编写与检查规范

以 Kotlin 官方《Coding conventions》为编写基准。普通代码遵循其省略冗余语法的建议，发布库遵循其额外的 API 约定。官方允许多种写法时，由当前项目的编辑器和格式化配置决定。下列参考覆盖该指南的各个主题，并给出 Android 与其他工具的适用条件。

## 写代码前

1. 确定文件所在的模块、源集、编译目标及用途。例如，同一个仓库中的 Android 应用、发布给外部的 SDK、JVM 单测和设备测试，可以有不同约束。查看仓库指引、同目录代码、适用于该路径的 `.editorconfig`、共享 IDE 设置、构建约定插件与 CI 检查。Gradle 脚本也检查 `[*.kts]` 自己的规则。
2. 先保证语义、兼容性和语言版本。对官方建议省略且**可安全省略**的写法，采纳该文件在项目 IDE 中的冗余提示。若 IDE 的个人偏好与官方约定冲突，使用对应场景的官方约定。若仓库明确规定了不同样式，保留项目可验证的约定，注明差异，风格统一任务再调整共享配置。
3. 新项目没有既定规则时，以 Kotlin 官方风格起步。开发 Android 应用本身不足以推断仓库采用了 Google Android Style、ktlint 或 ktfmt。

## 写什么，查哪里

| 正在做的改动 | 应用的规则 |
| --- | --- |
| 新建文件、布局类成员、命名、注解、换行、缩进、尾逗号 | [源码组织、命名与排版](references/layout-and-format.md) |
| 写函数、表达式、集合处理、空值逻辑、扩展或工厂 | [Kotlin 惯用写法与语义检查](references/idioms.md) |
| 处理冗余修饰符、Java 类型、覆写、库签名或 KDoc | [可见性、类型与公开 API](references/visibility-and-api.md) |
| 在 Android Studio、IntelliJ IDEA 或其他编辑器格式化，核实真实提示 | [编辑器操作与逐文件检查](references/editor-workflow.md) |
| 执行 Gradle 格式检查、detekt、Android lint，或确认 Google Android Style 的差异 | [项目工具与 Android 规则](references/gradle-and-android.md) |

普通业务代码通常写 `fun title() = "Inbox"`。若同一个函数是显式 API 模块对外发布的入口，写 `public fun title(): String = "Inbox"`，并说明调用者应了解的契约。保留真正限制访问的 `private`、`internal`、`protected`、`private set`，以及有意扩大可见性的 `public override`。[Kotlin 冗余修饰符](https://kotlinlang.org/docs/coding-conventions.html#modifiers-order) · [库的显式 API 模式](https://kotlinlang.org/docs/api-guidelines-simplicity.html#use-explicit-api-mode)

## 谁提供这些工具

| 来源 | 能力 | 在哪里执行 |
| --- | --- | --- |
| Kotlin 编译器 | 检查语法、类型、可见性和编译器选项。显式 API 模式可以把省略公开声明可见性或类型报告为警告或错误。 | 项目编译任务或 `kotlinc`。[编译器选项](https://kotlinlang.org/docs/compiler-reference.html) |
| Android Studio / IntelliJ IDEA 的 Kotlin 支持 | 提供 Kotlin 格式化器、整理导入和 IDE inspections。普通代码里“多余的 public”通常来自这里。 | **Reformat Code**、**Optimize Imports**、**Inspect Code**。默认 Kotlin 排版无需安装第三方格式器。[Kotlin 的 IDE 支持](https://kotlinlang.org/docs/coding-conventions.html#configure-style-in-ide) |
| Google Android 工具链 | Android lint 检查 Android API、资源、Manifest、可访问性等，既能在 Studio 展示，也能由 Android Gradle Plugin 执行。 | Android 模块的 `:模块:lint变体`，终端和 CI 均可运行。[Android lint](https://developer.android.com/studio/write/lint) |
| 项目另外接入的工具 | ktlint 做风格检查并能修复部分问题，ktfmt 做格式化，detekt 做 Kotlin 静态分析。Spotless 将选定的格式器接入构建。 | 项目声明的插件、脚本或固定版本 CLI。仅使用项目确实配置的工具。[Kotlin 代码质量工具](https://kotlinlang.org/docs/jvm-code-analysis.html) · [ktfmt](https://github.com/Kotlin/ktfmt) · [Spotless](https://github.com/diffplug/spotless) |

## 完成改动

1. 按项目使用的格式器处理本次修改的文件或变更行，按需优化导入。若唯一的写入任务会改写整仓，先跑只读检查，再在涉及的文件里修复。检查差异，保留用户原有修改。
2. 有连接到目标工程的 IDE 时，读取改动文件的实际诊断。对涉及语义的修复，先看声明、调用方和测试，再决定是否采纳。例如删掉 `private set` 会让调用方获得写权限。
3. 用仓库现有入口验证。运行适用的格式检查、静态分析、Android 变体 lint，以及与改动相关的编译或测试。纯 JVM 或 KMP 模块按其目标选择任务。KMP 有 Android 目标时可另查其 Android 部分。
4. 修复本次引入的问题，再跑原检查。交付时写明工具、模块或变体、检查结果。若未连接 IDE 或某项未能运行，标明该项和原因。只有在真实检查已运行并覆盖目标时，才报告对应检查通过。

规范来源为 [Kotlin Coding conventions](https://kotlinlang.org/docs/coding-conventions.html) 和 [Google 的 Kotlin in Android style guide](https://developer.android.com/kotlin/style-guide)。涉及新语言特性或随版本变化的菜单、规则、任务时，再查目标项目所用版本。
