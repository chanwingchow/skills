# 可见性、类型与公开 API

处理 IDE 的 “Redundant visibility modifier” 或 “Explicit type is redundant” 时，先定位声明的容器、继承关系、模块对外契约和编译配置。相同的代码片段在 App 和 SDK 中可以有不同的正确写法。[Kotlin 编码约定中的修饰符](https://kotlinlang.org/docs/coding-conventions.html#modifiers-order) · [库的额外约定](https://kotlinlang.org/docs/coding-conventions.html#coding-conventions-for-libraries)

## 逐项判断

| 场景 | 推荐做法 | 判断依据 |
| --- | --- | --- |
| 普通应用中有意公开的普通声明 | 省略默认的 `public`。单表达式返回类型显而易见时可推断，普通过程函数省略 `: Unit`。 | 去掉修饰或类型后，名称解析、可见性和行为都保持原意。 |
| 文件内工具、模块内部实现、仅子类使用的入口 | 按实际边界写 `private`、`internal`、`protected`。顶层 `private` 限当前文件，`internal` 限 Kotlin 模块，`protected` 用于成员。局部声明无需写可见性。 | 删除真正起作用的修饰符可能扩大 API。IDE 的 “can be private” 建议会收窄契约，先确认调用方和用途。 |
| 构造器或属性访问器 | 需要限制实例化时写 `class Session private constructor(…)`。要让外部只能读属性时保留 `private set`。 | getter 的可见性跟随属性，setter 可更严格。sealed 类构造器默认为 `protected`。 |
| 覆写成员 | 无意更改访问范围时可写 `override fun …`。若父类成员是 `protected` 或 `internal`，子类有意对外开放时保留 `public override`。 | 省略可见性的 override 继承被覆写成员的可见性。检查通过子类类型调用的代码。 |
| 发布的库或供其他团队依赖的 SDK | 按官方库约定显式写成员可见性、函数返回类型和属性类型，为公开成员写 KDoc。仅复用原契约的 override 可沿用原文档。 | 即使尚未启用编译器的显式 API 检查，这些也是库作者的风格建议。模块使用 `com.android.library` 只说明打包形式，还需判断交付对象和项目约定。 |
| 开启显式 API 模式的模块 | 对纳入检查并暴露给使用者的声明，按编译器要求显式写可见性和类型。查目标源集编译任务及约定插件中的 `explicitApi()`、`explicitApiWarning()`、`explicitApi = …` 或 `-Xexplicit-api=…`。 | strict 产生错误，warning 产生警告。Gradle 通常将其用于生产源。直接传编译参数时按实际作用域。主构造器、data 类主构造属性、访问器及 override 等有豁免。以目标版本的诊断为准。 |

判断语言行为时查 [可见性及覆写](https://kotlinlang.org/docs/visibility-modifiers.html)、[属性访问器](https://kotlinlang.org/docs/properties.html)、[sealed 构造器](https://kotlinlang.org/docs/sealed-classes.html#constructors)。判断编译约束时查 [显式 API 模式](https://kotlinlang.org/docs/whatsnew14.html#explicit-api-mode-for-library-authors) 和 [库作者指南](https://kotlinlang.org/docs/api-guidelines-simplicity.html#use-explicit-api-mode)。

下面的 `Badge.count` 允许任何调用方读取，写入只发生在类内。`VisibleBadge.label()` 则专门给外部调用。去掉它的 `public` 会让类外调用失去访问权限。

```kotlin
open class Badge {
    var count = 0
        private set

    fun increment() {
        count++
    }

    protected open fun label() = count.toString()
}

class VisibleBadge : Badge() {
    public override fun label() = super.label()
}
```

## 推断类型前看边界

- **Java 平台类型**。公开函数直接返回平台类型表达式时，显式写 Kotlin 返回类型。任何由平台类型表达式初始化的顶层或成员属性同样显式写类型，包括私有属性。局部值可按需要推断。按 Java 的实际空值契约选择 `T` 或 `T?`，例如 `private val region: String? = System.getenv("APP_REGION")`。IDE 展示的 `String!` 是提示记法，不能直接写成 Kotlin 源码类型。[平台类型编码约定](https://kotlinlang.org/docs/coding-conventions.html#platform-types) · [Java 互操作的空安全](https://kotlinlang.org/docs/java-interop.html#null-safety-and-platform-types)
- **库签名与 ABI**。公开属性或表达式体应给出面向调用者的类型，例如 `public fun labels(): List<String> = buildList { add("Inbox") }`。避免实现替换导致返回类型、可空性、可变性或 JVM 签名悄然改变。检查 Java 调用、命名参数、已有重载和模块已配置的 API/ABI 比对任务。若原 API 有重载，即使默认参数能覆盖相同的 Kotlin 用法，删除旧入口也可能破坏现有二进制调用方。[库的兼容性](https://kotlinlang.org/docs/api-guidelines-backward-compatibility.html)
- **普通函数中的显式类型**。在 block body 有返回值时按语言要求声明返回类型，返回 `Unit` 通常省略。表达式体、属性或局部变量只有在目标类型对推断、重载选择、可读性或上述契约没有额外作用时才简化。例如 `val selected: Long = 1` 改成 `val selected = 1` 会推断成 `Int`。函数类型里的 `() -> Unit` 也保留。[函数返回类型](https://kotlinlang.org/docs/functions.html) · [避免冗余结构](https://kotlinlang.org/docs/coding-conventions.html#avoid-redundant-constructs)

## 写给调用者的 KDoc

第一段概括调用后能得到什么，后续补上读者需要知道的输入限制、空值、顺序、副作用或异常。用 `[parameter]`、`[Type.member]` 关联符号。简单参数和返回值写进正文。说明较长时分出 `@param`、`@return`。扩展接收者可用 `@receiver`，主构造属性可用 `@property`，确有意义的异常与可执行示例可用 `@throws` 和 `@sample`。弃用 API 用 `@Deprecated` 注解。覆写改变了契约时补充变化。[KDoc 语法和标签](https://kotlinlang.org/docs/kotlin-doc.html) · [库文档指南](https://kotlinlang.org/docs/api-guidelines-informative-documentation.html)

```kotlin
/** 返回 [raw] 去掉首尾空白后的内容。空字符串和纯空白输入均返回 null。 */
public fun displayLabel(raw: String): String? = raw.trim().ifEmpty { null }
```
