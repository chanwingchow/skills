# Kotlin 源码组织、命名与排版

新建文件时先确定模块、源集和包，再选文件名。编辑已有文件时，先读取对这个路径生效的项目设置。以下各节给出 Kotlin 默认约定，排版示例便于核对 formatter 的结果。

## 文件、目录和类成员

| 场景 | 写法 |
| --- | --- |
| 纯 Kotlin | 目录按包分层，共同根包可以从目录中省去。例如共同根包为 `net.example.reader` 时，子包 `net.example.reader.notes` 对应源根下的 `notes/`。 |
| JVM 与 Java 混编 | 官方建议两种语言同源根、目录匹配完整包路径。项目已定义 Android、Gradle 或 KMP 源集时，将文件放在实际参与编译的相应目录。 |
| 文件主要声明一个类或接口 | 使用类型名加 `.kt`，例如 `MarginNote.kt`，同文件可以附带这个类型的通用扩展。 |
| 多个紧密相关的类型或只有顶层声明 | 按共同用途起 UpperCamelCase 文件名，例如 `NoteParsing.kt`。避免含义模糊的 `Util.kt`。相关声明可同文件，官方以几百行作为可读性参考。 |
| 扩展的归属 | 对类型所有使用者都有意义且能编辑该类型时，放在类型所在文件。只服务笔记导出功能的扩展放在导出代码附近。 |
| KMP 平台源集中的顶层声明 | 例如 `commonMain/kotlin/NoteClock.kt`、`jvmMain/kotlin/NoteClock.jvm.kt`、`androidMain/kotlin/NoteClock.android.kt`、`iosMain/kotlin/NoteClock.ios.kt`。共同源集无需后缀。JVM 根据文件名生成承载顶层函数和属性的类，同包同文件名可能导致编译冲突，即使两个函数名各异。仅含类的文件目前没有这种冲突，官方也建议可沿用平台后缀，便于将来添加顶层函数。 |

类内依次组织属性与 `init`、次构造函数、方法、`companion object`。调整现有代码时，保留属性初始化器与 `init` 的先后关系，它们按源码顺序执行。方法按读者理解调用流程的顺序组织，同组重载相邻，普通方法、成员扩展与私有辅助函数可以相邻。实现接口时沿用接口成员的顺序。嵌套类型靠近使用处，仅供外部使用、在类内未引用的嵌套类型放在末尾，可位于伴生对象之后。

例如，接口依次声明了 `open`、`close`，实现中可以在 `open` 后紧跟它调用的私有 `readHeader`，再写 `close`。按字母排序会把这条调用关系拆开。[Kotlin 源码组织](https://kotlinlang.org/docs/coding-conventions.html#source-code-organization) · [类初始化顺序](https://kotlinlang.org/docs/classes.html#initializer-blocks)

## 命名

| 对象 | 命名决策 |
| --- | --- |
| 包 | 优先选一个小写词作为每段，不用下划线。必须使用多词时 Kotlin 允许连写或 camelCase，以项目的包命名要求为准。 |
| 类、接口、对象 | 使用 UpperCamelCase。类型通常用名词或名词短语，名称表达职责，如 `NoteParser`。 |
| 函数、属性、局部变量 | 用 lowerCamelCase。函数常用动词，区分原地操作与返回新值的语义，例如 `reverse()` 与 `reversed()`。慎用 `Manager`、`Wrapper` 等缺少具体用途的名字。 |
| 缩写 | 在类型名等需要首字母大写的位置，两字母缩写可写 `IOChannel`，三字母及以上按一个词写，如 `JsonReader`。 |
| 构造式命名 | 返回抽象类型且像构造器一样使用的工厂可以与返回类型同名。若有特殊语义，将它写进名字，如 `NoteId.fromExternalKey`。返回 `Unit` 的 `@Composable` 函数用 UpperCamelCase，如 `NoteHeader`。 |
| 测试方法 | 测试中允许下划线及反引号包住的带空格名字。运行在 Android 设备上的测试需要 API 30 或以上才支持含空格的方法名。要覆盖更低 API，可用 `loadNote_returnsCachedTitle`。本地 JVM 测试按其运行器和项目规则处理。 |
| 常量 | `const val`，或顶层及对象中无自定义 getter、值深度不可变的 `val`，用大写下划线名，如 `MAX_NOTE_BYTES`。引用可变数据或有行为的对象用 lowerCamelCase。 |
| 单例引用、枚举 | 持有单例的属性也可按对象名风格命名。枚举项允许 `NEEDS_SYNC` 或 `NeedsSync`，同一枚举沿用同一风格。 |
| 配对属性 | 同一概念以公开属性提供视图、用私有属性存储时，私有属性名可由公开名加前导下划线得到，如 `_notes` 和 `notes`。普通私有字段继续按其职责命名。 |

例如，`val cache = mutableMapOf<Int, String>()` 即使在顶层也用小驼峰，`val` 只固定引用，表的内容仍会变化。[Kotlin 命名规则](https://kotlinlang.org/docs/coding-conventions.html#naming-rules) · [测试方法命名](https://kotlinlang.org/docs/coding-conventions.html#names-for-test-methods) · [后备属性](https://kotlinlang.org/docs/properties.html#backing-properties)

## 空格、花括号和冒号

- 每级四个空格，使用空格缩进。通常将 `{` 放在起始结构所在行，将 `}` 放在与该结构同级的单独一行。长类头有下节所述的可选写法。避免手工填充空格以纵向对齐变量名、等号和行尾注释。
- 二元运算写成 `offset + size`，一元运算贴操作数，如 `!ready`、`offset++`，范围写作 `0..last` 或 `0..<size`。控制关键字与左括号留空格，如 `if (ready)`，函数调用、方法声明与主构造写成 `load(id)`、`fun load(id: Int)`、`class Row(id: Int)`。
- 圆括号和方括号内缘紧凑，如 `rows[index]`。访问和引用写作 `row.title`、`row?.title`、`Row::title`。泛型写作 `Map<Int, String>`，可空类型写作 `String?`。普通行注释从 `// ` 开始。
- 声明类型时冒号紧跟声明名或右括号，如 `val id: Long`、`fun size(): Int`。子类型关系、类型上界、构造器委托、匿名对象的冒号两侧留空格，如 `class Store<T : Any> : Source<T>`、`constructor() : this(0)`、`object : Runnable`。注解的使用点目标保持 `@file:JvmName`、`@get:Rule` 的语法。[缩进](https://kotlinlang.org/docs/coding-conventions.html#indentation) · [横向空白](https://kotlinlang.org/docs/coding-conventions.html#horizontal-whitespace) · [冒号](https://kotlinlang.org/docs/coding-conventions.html#colon)

## 声明、修饰符和注解

- 短主构造和短函数签名可占一行。较长时，左括号后换行，每个形参独占一行且缩进一级，右括号另起一行。返回类型或第一个父类型可紧接右括号。继承类在实现的接口之前，多项展开时每个接口单独一行。很长的父类型列表可自冒号后统一另起、缩进一级。长类头与类体之间可空一行，或把左花括号放到独立行。
- 注解在修饰符前。修饰符按下表自上而下排列。每格是同一顺序位置的候选词，仅使用适用于该声明的词。

| 先后 | 修饰符 |
| --- | --- |
| 1–4 | `public / protected / private / internal` → `expect / actual` → `final / open / abstract / sealed / const` → `external` |
| 5–9 | `override` → `lateinit` → `tailrec` → `vararg` → `suspend` |
| 10–13 | `inner` → `enum / annotation / fun`（`fun interface`） → `companion` → `inline / value` |
| 14–16 | `infix` → `operator` → `data` |

- 注解通常在声明上方逐行书写，缩进与声明一致。多个无参注解可在同一行，一个无参注解也可与声明同一行。文件注解置于文件头注释之后、`package` 之前，与包声明间隔一个空行。
- 单表达式函数优先采用表达式体。表达式或属性初始化器过长时，把 `=` 留在上一行，下一行缩进四格。简单只读 getter 可写一行，如 `val isBlank: Boolean get() = text.isBlank()`。复杂 getter、setter 各自另起一行。

```kotlin
internal class NoteIndex(
    private val titles: Map<Long, String>,
    private val fallbackTitle: String,
) {
    fun titleFor(id: Long): String =
        titles[id]?.takeIf { it.isNotBlank() } ?: fallbackTitle
}
```

示例中的主构造参数和表达式体都使用普通的一级缩进，可用项目 formatter 检查这两个位置。[类头](https://kotlinlang.org/docs/coding-conventions.html#class-headers) · [修饰符顺序](https://kotlinlang.org/docs/coding-conventions.html#modifiers-order) · [注解](https://kotlinlang.org/docs/coding-conventions.html#annotations) · [文件注解](https://kotlinlang.org/docs/coding-conventions.html#file-annotations) · [函数](https://kotlinlang.org/docs/coding-conventions.html#functions) · [属性](https://kotlinlang.org/docs/coding-conventions.html#properties)

## 控制流、调用链和 lambda

- `if` 或 `when` 的条件要跨行时，后续条件缩进一级，将条件结束和代码块开始写在单独一行 `) {`，分支体使用花括号。`else`、`catch`、`finally` 和 `do … while` 的 `while` 跟在前一个 `}` 同行。短 `when` 分支写作 `0 -> emptyList()`，复杂分支间可以空行。
- 长调用在 `(` 后换行，实参缩进四格。同组短实参可以同行，例如几何坐标。命名实参的等号两侧留空格。链式调用换行时，把 `.` 或 `?.` 放在续行开头、相对起始表达式缩进一级。通常从第一步调用起换行，可按语义保留一个紧密相连的首调用。
- 仅有一个 lambda 实参时，尽量写在圆括号外，如 `notes.filter { it.isPinned }`。lambda 的大括号内侧、参数箭头两侧留空格。多行 lambda 通常在首行写参数和箭头，下一行开始正文。参数列表本身跨多行且过长时，箭头可单独一行。标签紧贴左大括号，如 `visit@{`。

```kotlin
fun visibleTitles(titles: List<String>, prefix: String): List<String> {
    if (titles.isEmpty() ||
        prefix.isBlank()
    ) {
        return emptyList()
    }
    return titles
        .filter { it.startsWith(prefix) }
        .map { it.trimEnd() }
}
```

示例将两个短 lambda 留在各自的调用行，读者能沿左侧的点号查看处理顺序。[控制流排版](https://kotlinlang.org/docs/coding-conventions.html#control-flow-statements) · [调用](https://kotlinlang.org/docs/coding-conventions.html#method-calls) · [调用链](https://kotlinlang.org/docs/coding-conventions.html#wrap-chained-calls) · [Lambda](https://kotlinlang.org/docs/coding-conventions.html#lambdas)

## 尾逗号和 KDoc 排版

多行**声明处**鼓励保留末项逗号，例如前面的 `NoteIndex` 主构造。**调用处**允许按团队风格选择。IDE 的 Kotlin Code Style 在 Other 页提供尾逗号设置。先看当前 formatter 对两种位置各自的配置。

语法可容纳尾逗号的位置还有枚举项、调用实参、类属性与主构造参数、函数形参（含可省类型的形参及 setter 参数）、下标参数、lambda 参数、`when` 分支的多个匹配条件、注解中的数组字面量、类型实参、类型形参和解构声明。选择其中一个列表换行时再按项目规则处理末项。

简短 KDoc 可写成单行 `/** 当前页可见的笔记数。 */`。多行说明的 `/**` 单独一行，正文每行以 ` *` 对齐，` */` 单独结束。首段概括行为，后续段落可说明边界条件或调用示例。[尾逗号](https://kotlinlang.org/docs/coding-conventions.html#trailing-commas) · [文档注释](https://kotlinlang.org/docs/coding-conventions.html#documentation-comments) · [KDoc 语法](https://kotlinlang.org/docs/kotlin-doc.html#kdoc-syntax)
