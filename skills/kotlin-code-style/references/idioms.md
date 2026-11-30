# Kotlin 惯用写法与语义检查

下列取舍对应官方编码约定中的「避免冗余」和「语言特性的惯用方式」。编辑时保留返回值、异常、执行次数和顺序。重构公开 API 时另查[可见性与类型](visibility-and-api.md)。官方另有可按需选用的短例，如 `use` 管理资源、解构遍历 Map 和 `by lazy` 延迟初始化。[编码约定](https://kotlinlang.org/docs/coding-conventions.html#idiomatic-use-of-language-features) · [Kotlin Idioms](https://kotlinlang.org/docs/idioms.html)

## 变量、集合与参数

- 初始化后没有重新赋值，用 `val`。调用方只读时，参数、属性和返回值优先用 `Collection`、`List`、`Set`、`Map`，创建时选相应的 `listOf` 等工厂。`val` 固定引用，`List` 提供只读接口。若调用者需要快照，要考虑其他持有者能否修改底层集合或元素。[集合接口与可变性](https://kotlinlang.org/docs/collections-overview.html#read-only-and-mutable-collections)
- 新函数的多个重载若只是在转发相同默认值，优先在主函数写默认参数。多个同类基本类型或布尔参数看不出含义时，写成 `resize(width = 96, height = 48, crop = true)`。Kotlin 调用 Java 方法不能依赖命名实参。已经发布的重载与参数名先审兼容性。[函数与命名实参](https://kotlinlang.org/docs/functions.html#named-arguments)
- 多处出现同一个复杂泛型或函数类型，可用有业务含义的 `typealias`。若只为解决重名，使用文件级 `import … as …`。类型别名仍代表原类型。需要编译器区分两个值类型时，应另作类型设计。[类型别名](https://kotlinlang.org/docs/type-aliases.html)

## 表达式、控制流与集合遍历

- 需要一个结果时优先用表达式形式，例如 `val name = if (isGuest) guestName else accountName`，或在 `try` / `when` 外赋值或返回。二选一通常用 `if`，三项及以上可用 `when`。使用 `when` guard 且将多个布尔表达式组合时显式分组，例如 `is Draft if (entry.isEmpty || entry.isExpired) -> …`。使用模块语言版本支持的语法。[条件表达式与 guard](https://kotlinlang.org/docs/control-flow.html#guard-conditions) · [条件写法](https://kotlinlang.org/docs/coding-conventions.html#if-versus-when)
- 对 `Boolean?`，只在确认为真时执行就写 `flag == true`，只在确认为假时执行就写 `flag == false`。两者都跳过 `null`。若流程给 `null` 独立含义，应显式建模三种结果。简化 `?.`、`?:`、`!!` 前检查空值行为、异常时机和有副作用的 getter。[Kotlin 空安全](https://kotlinlang.org/docs/null-safety.html)
- 筛选、映射、取首个匹配值时优先可读的标准库操作。单纯遍历执行副作用优先 `for`，可空接收者的 `items?.forEach { … }`、已有操作链的结尾可以用 `forEach`。复杂链要看中间集合、短路、非局部返回和提前退出。一遍循环更清楚时保留循环。[循环约定](https://kotlinlang.org/docs/coding-conventions.html#loops)
- 排他上界用项目版本支持的 `start..<end`，旧版本可用 `start until end`。不需要索引时直接遍历元素，确实需要索引时可用 `items.indices` 或 `withIndex()`。改范围时复核空集合、末元素和整数边界。[区间与数列](https://kotlinlang.org/docs/ranges.html)

## Lambda 与作用域函数

短小、没有嵌套的单参数 lambda 可用 `it`。嵌套且有参数时给各层参数起名，如 `groups.any { group -> group.items.any { item -> item.active } }`。lambda 的末表达式直接作为结果。需要多次带标签返回时，先考虑整理分支或改用匿名函数，保留原本的退出范围。[Lambda 参数与返回](https://kotlinlang.org/docs/coding-conventions.html#lambda-parameters)

| 希望结果是什么 | lambda 中如何引用对象 | 可用的作用域函数 |
| --- | --- | --- |
| 原对象，用于配置它 | `this` | `apply` |
| 原对象，顺便记录或观察 | 参数，通常为 `it` | `also` |
| 计算得到的新值 | 参数，通常为 `it` | `let`，可结合安全调用 |
| 计算得到的新值，需要频繁用到接收者成员 | `this` | 扩展 `run` 或 `with(receiver) { … }` |

无接收者的 `run { … }` 可将几步局部语句作为表达式。避免层层嵌套造成 `this` / `it` 指代不明。特别注意 `value?.let { transform(it) } ?: fallback`，当 `transform` 本身返回 `null` 时也会触发回退。[作用域函数选择表](https://kotlinlang.org/docs/scope-functions.html#function-selection)

## 字符串与可省略的语法

- 插值优先用模板。简单变量写 `"$name"`，复杂表达式或需要限定标识符边界时保留花括号，如 `"${name}Suffix"`。长文本需要原样换行时可用三引号，按目标结果选 `trimIndent()` 去共同缩进，或 `trimMargin()` 用边界符控制缩进。对 JSON、协议文本或快照先确认实际字符，尤其是首尾换行。项目语言版本支持时，可用多美元插值处理大量字面 `$` 的模板。[字符串与多美元插值](https://kotlinlang.org/docs/strings.html)
- 一行一个语句，省可选分号，枚举项后还有成员时保留分隔用的分号。通常省略返回 `Unit` 的普通过程函数的返回类型。把块体改成表达式体前检查实际返回值，例如 `fun add() { items.add(x) }` 原本返回 `Unit`，`fun add() = items.add(x)` 会暴露 `Boolean`。[避免冗余结构](https://kotlinlang.org/docs/coding-conventions.html#avoid-redundant-constructs) · [枚举成员](https://kotlinlang.org/docs/enum-classes.html)

## 属性、扩展、中缀与工厂

- 无参操作同时满足计算便宜或已缓存、正常使用不会抛异常、对象状态不变时结果稳定，才优先表示为只读属性。发起 I/O 或明显改变状态的操作保留能说明动作的函数名。公开项目已有的函数与属性互换时关注兼容性。[函数与属性](https://kotlinlang.org/docs/coding-conventions.html#functions-vs-properties)
- 函数主要操作同一个对象时，可设计为扩展，让调用点直接表达意图。单一使用者对应的扩展放调用方附近，按需要设为局部、成员、文件私有或模块内部。对公共使用者有明确价值再公开。[Kotlin 扩展](https://kotlinlang.org/docs/extensions.html)
- 两侧对象承担相似角色、操作不修改接收者时才考虑 `infix`，如配对或组合。命令式的变更操作用普通方法调用。工厂用名称传达与普通构造的区别，如 `fromEpochSeconds`。确无额外语义时才考虑与类型同名。多个构造器没有不同的父构造委派且不能用默认参数统一时，可考虑命名工厂。[中缀与工厂](https://kotlinlang.org/docs/coding-conventions.html#infix-functions)
