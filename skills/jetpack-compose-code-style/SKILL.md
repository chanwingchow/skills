---
name: jetpack-compose-code-style
description: 编写、修改或审查 Android Jetpack Compose 的界面、状态、Modifier 或组件库 API 时，按 Android 与 AndroidX 官方规范处理，并用 Android Studio、IntelliJ IDEA 和仓库已有的格式化、编译与 lint 工具验证。适用于含 @Composable 或 Compose UI 改动的 Kotlin 代码。
---

# Jetpack Compose 编写与检查规范

先看改动属于应用界面、供其他团队调用的组件库，还是 AndroidX 框架。Android 官方的两份编写指南对三者使用不同的要求等级。再确认模块、源集、调用者、Compose Runtime/UI/Material 版本与 Kotlin 插件，读取仓库指引、路径生效的格式配置和 CI 任务。普通 Kotlin 排版沿用项目约定；遇到 Compose 专用规则，例如返回 `Unit` 的组合函数命名，按相应 API 的契约处理。[Android 官方规范入口](https://developer.android.com/develop/ui/compose/api-guidelines) · [Kotlin 代码约定](https://kotlinlang.org/docs/coding-conventions.html)

## 按改动查阅

| 正在编写或审查 | 使用的参考 |
| --- | --- |
| 函数命名、稳定性契约、元素和布局、Modifier 工厂、parent data、可提升状态类型 | [Compose API 规则与适用对象](references/compose-api.md) |
| 自定义组件或设计系统的分层、参数、默认值、插槽、语义、KDoc、兼容性 | [组件 API 的设计与演进](references/component-api.md) |
| 状态所有权、保存与恢复、Flow、协程、副作用、重组与性能 | [状态、副作用与性能](references/state-and-runtime.md) |
| 布局与输入、自适应、资源与主题、可访问性、预览、测试、Views 互操作 | [界面实现与行为验证](references/ui-and-testing.md) |
| 在 Android Studio、IntelliJ IDEA 或其他编辑器格式化，终端运行编译、Android lint 和仓库检查 | [编辑器、Gradle 与 CI](references/editor-and-lint.md) |

## 编写和交付

1. 从调用点设计接口。识别谁拥有状态、什么事件可以改变它、谁负责恢复。UI 元素将调用方的 `modifier` 交给代表整个组件的根节点。为已有发布 API 保留调用方式及二进制契约。
2. 把任务放在与行为一致的位置。组合可以多次执行或被丢弃。点击触发的导航放进点击回调，订阅随正确的键启动和释放，需要跨屏幕存在的工作由相应所有者管理。
3. 用仓库约定的格式器处理改动，在 IDE 中按需要整理 imports、查看实时报错。终端环境先发现模块和任务，再执行覆盖该源集的编译、相应变体的 Android lint 以及 CI 已有的格式检查。对行为变更选择能验证它的交互、语义或状态恢复测试。
4. 看实际报告和 diff。修复本次问题后重跑对应检查。报告具体动作、模块、变体、结果和未验证项。lint 能发现部分模式，状态所有权、点击区域、插槽生命周期和 API 兼容性还需读调用代码或验证行为。

官方文档核对日期为 2026-11-30。遇到实验注解、废弃 API、检查 ID 或编辑器功能差异时，以目标项目解析到的版本及其对应发布说明为准。[AndroidX Compose 发布索引](https://developer.android.com/jetpack/androidx/releases/compose)
