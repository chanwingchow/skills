# 组件 API 的设计与演进

以下对应 AndroidX 的组件专门指南。它适用于发射 UI 的组合组件；返回值工厂另见 [Compose API 规则](compose-api.md)。组件**取名**一章对框架和库是 MUST、对应用是 MAY；依赖和相关类型对框架是 MUST、库是 SHOULD、应用是 MAY；参数一章对框架是 MUST、库和应用是 SHOULD。通用的组合函数大小写另有自己的等级。[AndroidX 组件指南](https://android.googlesource.com/platform/frameworks/support/+/androidx-main/compose/docs/compose-component-api-guidelines.md)

## 决定要公开的能力

| 决策点 | 写法 |
| --- | --- |
| 目的与分层 | 从调用者的一项明确需求出发。底层构件提供可组合的单一能力，高层组合提供有明确主张的默认行为。现有原语组合已经足够简单时可以直接使用。 |
| 组件或 Modifier | 给任意单个节点增加装饰或行为适合 Modifier。引入新的 UI 结构、有独立职责或需要组合多个节点时使用组件。 |
| 名称 | `Basic…` 可用于没有特定设计系统装饰的基础部件。高层变体用设计意图或用途区分。公司或项目前缀要有实际区分价值。 |
| 依赖 | 把组件特有的数据、行为和可选项放在签名上。主题一类全树依赖可以作为可覆盖的参数默认值。使调用者能识别和替换对其重要的输入。 |
| 样式与变体 | 明显不同的交互职责采用不同组件。只需按状态计算颜色或高度时，使用具体默认值或用途明确的策略类型。避免在一个 `ComponentConfiguration` 中混装布局、内容、事件和样式。Compose 的实验性 Styles API 应单独按当前项目版本判断。 |

[组件分层与命名](https://android.googlesource.com/platform/frameworks/support/+/androidx-main/compose/docs/compose-component-api-guidelines.md) · [Compose 架构分层](https://developer.android.com/develop/ui/compose/layering) · [Styles 的官方状态说明](https://developer.android.com/develop/ui/compose/styles/styles-update)

## 参数、状态与插槽

- 优先按**必填参数 → 第一个可选参数 modifier → 其他可选参数 → 主内容槽**排列。组内先写主要数据和动作，再写定制细节，把相关参数放在一起。按钮的点击属于固有行为，应提供显式回调；调用方可用 Modifier 完成的外部留白无需再加专用参数。主内容槽即使必填也能放在最后，常规组件避免让尾随 lambda 意外指向事件回调。[组件参数](https://android.googlesource.com/platform/frameworks/support/+/androidx-main/compose/docs/compose-component-api-guidelines.md)
- 区分缺席、空值和默认值。例如 `leadingIcon = null` 表示没有图标；默认颜色直接声明成可访问的默认表达式。包装组件也应能复用同一默认值。简单表达式可以内联，多组相关默认值可放在公开的 `FooDefaults`。多状态的颜色、高度映射可提取为 `FooColors`、`FooElevation` 等用途明确的类型。[组件默认值与相关类](https://android.googlesource.com/platform/frameworks/support/+/androidx-main/compose/docs/compose-component-api-guidelines.md)
- 普通值传 `T`。需要调用方掌控简单控件时公开值和 `on…Change`；需要延后读取时可传 `() -> T`。直接接收 `State<T>` 会绑定输入实现，接收 `MutableState<T>` 会共享写权限。像 `TextFieldState`、`LazyListState` 这样维护编辑、滚动等领域契约的状态对象有独立价值。[状态提升](https://developer.android.com/develop/ui/compose/state-hoisting) · [状态式文本输入](https://developer.android.com/develop/ui/compose/text/user-input)
- 提供可替换的组合内容时，优先用普通 `@Composable` 插槽。多槽组件若需由调用者自行安排子项，可补一个单 `content` 槽的重载。选择 `RowScope`、`ColumnScope`、`BoxScope` 等接收者时，需能解释槽中传入多个子项时如何排列。按需组合子项的惰性容器可以使用内容 DSL，简单场景先考虑普通参数和插槽。[组件插槽与 DSL](https://android.googlesource.com/platform/frameworks/support/+/androidx-main/compose/docs/compose-component-api-guidelines.md)
- 父布局从横排切到竖排时，仍然可见的同一插槽应尽量保持身份、输入和副作用。优先保持调用点稳定；确实跨结构移动时，可用记住的 `movableContentOf` 并正确接收最新输入。对于确实消失的内容，按可见性和容器生命周期处置。[组合实例身份](https://developer.android.com/develop/ui/compose/lifecycle) · [插槽的生命周期](https://android.googlesource.com/platform/frameworks/support/+/androidx-main/compose/docs/compose-component-api-guidelines.md)

下面是 Material 3 模块中的开关行示例。点击整行或通过辅助技术激活时，只有一个开关目标；标签由调用者提供，生产代码从资源取值。

```kotlin
@Composable
fun PreferenceSwitch(
    label: String,
    checked: Boolean,
    onCheckedChange: (Boolean) -> Unit,
    modifier: Modifier = Modifier,
) {
    Row(
        modifier = modifier
            .toggleable(
                value = checked,
                role = Role.Switch,
                onValueChange = onCheckedChange,
            )
            .sizeIn(minHeight = 48.dp)
            .padding(horizontal = 16.dp),
        verticalAlignment = Alignment.CenterVertically,
    ) {
        Text(text = label, modifier = Modifier.weight(1f))
        Switch(checked = checked, onCheckedChange = null)
    }
}
```

调用方的修饰符交给根 `Row`，内部的点击行为包住留白；`Switch` 的回调置空，整行统一处理点击与选中语义。在项目中核对 Material 导入、主题与间距约定。[Compose 无障碍默认行为](https://developer.android.com/develop/ui/compose/accessibility/api-defaults)

## 文档、工具与兼容性

- 公开组件的 KDoc 首句说明用途，再写行为与状态责任，给调用示例或 `@sample`，必要时链接关联 API。按签名顺序说明参数和插槽期望；含义明显的末尾主内容槽可按项目规则省略说明。本章与开发工具章对框架是 SHOULD，对库与应用是 MAY。[KDoc](https://kotlinlang.org/docs/kotlin-doc.html) · [组件文档结构](https://android.googlesource.com/platform/frameworks/support/+/androidx-main/compose/docs/compose-component-api-guidelines.md)
- 合并语义时保留每个独立操作；从低层 API 开始构建时，参照同类标准组件的角色、状态和动作。让调用者可用根 Modifier 扩充语义。让预览在首帧呈现确定状态，能注入示例数据；必要时才用 `LocalInspectionMode` 替代受限的外部操作。通过状态参数或已有交互测试基础设施使组件可做截图与语义验证。[无障碍语义](https://developer.android.com/develop/ui/compose/accessibility/semantics) · [Compose Preview](https://developer.android.com/develop/ui/compose/tooling/previews)
- 组件 API 演进对框架和组件库是 MUST，对应用是 MAY。保留已发布参数、默认值的调用能力和旧 JVM 签名。新增可选参数通常放到末尾或主内容 lambda 前。即使新参数带默认值，也会改变已编译调用方链接的签名。指南给出的做法是让保留旧签名的重载委托到新实现，通过 `DeprecationLevel.HIDDEN` 维护二进制入口；采用前还要测试旧源码。[组件 API 演进](https://android.googlesource.com/platform/frameworks/support/+/androidx-main/compose/docs/compose-component-api-guidelines.md) · [Kotlin 库向后兼容性](https://kotlinlang.org/docs/api-guidelines-backward-compatibility.html)
- 例如，旧调用 `PlanRow(label, modifier, slot)` 把内容作为括号内的第三个位置参数。若在插槽前插入新的 Boolean 参数，隐藏旧重载会使这行源码重编译失败。需要保留这种用法时可让旧重载继续对源码可见，保留原来的默认参数并委托，新增另一个显式接收 Boolean 的重载。验收时重新编译旧的位置、具名、尾随 lambda 及相关函数引用，再用由旧版 AAR 编译的客户端直接加载新版 AAR；省略默认参数的调用也要覆盖。[Kotlin 对源码兼容与二进制兼容的说明](https://kotlinlang.org/docs/api-guidelines-backward-compatibility.html)
