# Compose API 规则与适用对象

AndroidX 的 API 指南覆盖所有使用 Compose 编译器与运行时的代码。先按 API 的消费者判断层级，例如供多个团队调用的内部设计系统属于组件库。以下强度依次列出**框架 / 组件库 / 应用**。“必需”对应 MUST，“建议”对应 SHOULD，“可选”包括 MAY 及该条未指定的受众。章节中的例外和子条款仍然适用。[Android 的受众定义](https://developer.android.com/develop/ui/compose/api-guidelines) · [AndroidX API 指南原文](https://android.googlesource.com/platform/frameworks/support/+/androidx-main/compose/docs/compose-api-guidelines.md)

## Kotlin 与组合函数声明

| 声明 | 如何命名与审查 | 强度 |
| --- | --- | --- |
| 一般 Kotlin 代码 | 遵循 Kotlin 官方的组织、可见性、命名和排版惯例，再应用 Compose 约定。 | 必需 / 建议 / 建议 |
| 深度不可变常量、单例常量、密封层级中的固定值、枚举成员 | Compose API 风格使用 `PascalCase`，例如 `DefaultCornerRadius`。已有库和应用可考虑仓库的一致性。仅凭 `val` 无法判定深度不可变。 | 必需 / 建议 / 可选 |
| 返回 `Unit` 的 `@Composable` | 使用以大写开头的名词或名词短语。写 `AccountBadge`、`AccountTheme`；即使没有发射 UI，返回类型仍决定该约定。 | 必需 / 必需 / 建议 |
| 返回其他值的 `@Composable` | 遵循普通 Kotlin 函数的小写开头惯例，例如 `accountBadgeColor()`；避免与返回类型同名的大写工厂。普通非组合工厂另按 Kotlin 惯例。 | 必需 / 必需 / 可选 |
| 在组合内记住并返回可变对象的工厂 | 工厂名称以 `remember` 开头，例如 `rememberAccountPickerState()`。订阅、转换等操作按其主要职责命名。 | 必需 / 必需 / 建议 |
| `CompositionLocal` 键 | 根据所提供的值命名，避免以 `Local` 或 `CompositionLocal` 为名词后缀。缺少更好的描述时可用前缀，例如 `LocalAccountPalette`。 | 对后缀的限制为 必需 / 必需 / 可选 |

排版、导入和普通 Kotlin 构造函数的约定查 Kotlin 指南；对上述 Compose 特例，先看实际返回类型再处理 IDE 的命名提示。[Kotlin coding conventions](https://kotlinlang.org/docs/coding-conventions.html) · [AndroidX 命名与 Kotlin 基线](https://android.googlesource.com/platform/frameworks/support/+/androidx-main/compose/docs/compose-api-guidelines.md) · [CompositionLocal 的用法](https://developer.android.com/develop/ui/compose/compositionlocal)

## 元素、布局与 Modifier

- **元素**发射自己的根 UI 节点并返回 `Unit`。如果调用者既要展示组件又要请求滚动，将滚动操作放在传入的状态对象上。框架和库不得在同一个组合函数里既发射节点又返回供调用者使用的值。对元素与布局章节，应用属于“建议”受众。[AndroidX 元素与布局规则](https://android.googlesource.com/platform/frameworks/support/+/androidx-main/compose/docs/compose-api-guidelines.md)
- **一个根元素接收一个外部 Modifier**。名称为 `modifier`，类型为 `Modifier`，通常以空链 `Modifier` 作默认值，位于其他可选参数之前。在最外层代表该元素的布局上应用一次，内部修饰追加在调用方链之后。没有自然尺寸、需要调用者提供尺寸的绘制元素可以要求必填 `modifier`。Theme/provider、返回值的工厂和单纯运行 effect 的声明各自按其职责设计。[Modifier 设计与使用](https://developer.android.com/develop/ui/compose/modifiers) · [AndroidX 组件参数](https://android.googlesource.com/platform/frameworks/support/+/androidx-main/compose/docs/compose-component-api-guidelines.md)
- **布局**将唯一或主要的内容槽通常命名为 `content` 并放在最后，便于尾随 lambda；具有特定语义的附加槽按用途命名。排序时允许必填的主内容槽在可选参数之后。[AndroidX 布局 API](https://android.googlesource.com/platform/frameworks/support/+/androidx-main/compose/docs/compose-api-guidelines.md)
- **自定义 Modifier** 对外使用 `fun Modifier.feature(…): Modifier`，保留接收者链，封装具体的 `Modifier.Element` 实现。先看是否能组合既有修饰符。底层可复用行为可用 `Modifier.Node` 加 `ModifierNodeElement`，正确实现节点创建、更新和元素相等性。组合工厂允许在调用处读取 Local 和使用组合 API；需要在修饰符实际安装的位置解析 Local 时，使用支持消费者能力的 Node。现行指南已不推荐用 `Modifier.composed` 实现新修饰符。[自定义 Modifier 与 Node](https://developer.android.com/develop/ui/compose/custom-modifiers)
- **Parent data** 用于父布局解释每个直接子项的配置。把子项修饰符暴露在父布局的接收者 scope 中，由调用者显式附到直接子项上，例如在 `RowScope` 中给子项设 `weight`。自定义 `ParentDataModifierNode` 单向向父传递无状态配置；由输入变化驱动更新。这样子组件本身也能在别的容器里使用。[Parent data 规则](https://android.googlesource.com/platform/frameworks/support/+/androidx-main/compose/docs/compose-api-guidelines.md) · [Modifier 的范围安全](https://developer.android.com/develop/ui/compose/modifiers)

## 稳定性、受控 API 与可提升的状态类型

- `@Immutable` 承诺外部可见数据在构造后深度不可变。`@Stable` 允许变化，但读取者须能观测公开属性变更，公开属性的类型也应稳定。对自定义 `equals`，同一对稳定对象在其生命期内必须始终给出相同结果，三类受众均适用。可变数据类在字段变化后可能破坏这条承诺。[Stable 契约](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Stable) · [稳定性诊断](https://developer.android.com/develop/ui/compose/performance/stability/fix)
- 对已发布的稳定版本，框架和库应正确标注公开类型，保留已有的 `@Stable` / `@Immutable` 承诺。先前未标注的公开非 final 类型可能已有外部子类，禁止事后给它追加这两种承诺。[AndroidX 稳定类型规则](https://android.googlesource.com/platform/frameworks/support/+/androidx-main/compose/docs/compose-api-guidelines.md)
- 可由外部控制的组件公开值和事件。观察状态时只需要最新值，允许跳过中间值或重复读取；重复的用户事件可能各自有意义。用状态对象聚合必须一起保持一致的值与策略，例如索引和范围，调整范围时在对象内部保持索引合法。[提升状态](https://developer.android.com/develop/ui/compose/state-hoisting) · [状态与事件](https://developer.android.com/develop/ui/compose/architecture)
- 组件专用状态类型通常叫 `FooState`，可提供 `rememberFooState()` 作为默认参数。若必须由调用方配置，则要求显式传入。框架和库禁止用 `null` 暗示内部另建状态。需支持替换策略时，库可公开接口和同名的普通默认工厂；有共同约束需强制执行时可考虑抽象基类。应用内可从具体类型开始。注解及扩展能力依其实际契约决定。[AndroidX 提升状态类型、默认策略与扩展](https://android.googlesource.com/platform/frameworks/support/+/androidx-main/compose/docs/compose-api-guidelines.md)
