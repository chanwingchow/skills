# 状态、副作用与性能

## 从所有者和存活期决定写法

- 组合函数根据输入和可观察状态生成界面。保证重复执行得到相同效果，允许 Compose 跳过、取消或调整执行顺序。读取外部状态应接到可观察类型；原地改普通 `MutableList` 或对象普通 `var` 不能可靠通知 UI。使用不可变快照并替换，或采用能观察相应修改的 snapshot 集合。[组合的思维模型](https://developer.android.com/develop/ui/compose/mental-model) · [Compose State](https://developer.android.com/develop/ui/compose/state)
- 每个事实确定一个所有者。将共享状态提升到所有读取者的最低共同祖先，且至少与最高的写入者同层；总是响应同一事件一起改变的状态放在一起。单个组件自己的展开状态可以保留在内部。将值向下传、事件向上传。复杂 UI 行为可交给普通状态持有类，屏幕级业务状态可由 ViewModel 提供，叶子组件只接收它需要的输入及动作。[状态提升](https://developer.android.com/develop/ui/compose/state-hoisting) · [单向数据流](https://developer.android.com/develop/ui/compose/architecture)
- Android UI 收集 Flow 优先用已接入的 `collectAsStateWithLifecycle()`，共享平台代码可选 `collectAsState()`。主题等整棵子树都适用的环境依赖可以用 `CompositionLocal`，提供合适的默认值，方便测试与预览。屏幕专有的 ViewModel 在屏幕边界获取。`compositionLocalOf` 跟踪读取位置，`staticCompositionLocalOf` 的值变化会使提供者的整个内容重新组合，适合很少变化的值。[状态适配](https://developer.android.com/develop/ui/compose/state) · [CompositionLocal](https://developer.android.com/develop/ui/compose/compositionlocal)

| 希望保留什么 | 选择与边界 |
| --- | --- |
| 相同组合位置的对象或缓存 | `remember` 跨重组。输入变化需要重新计算时，将这些输入作为键。调用位置移除后，其记忆通常随之丢弃。列表重排需维护逻辑身份。 |
| 配置重建后还需同一个实例 | 在支持的版本和宿主下可用 `retain`；值及键避免引用已销毁的 Activity、View 等对象。屏幕业务状态也可由适当作用域的 ViewModel 持有。两者都不能单独覆盖进程死亡。 |
| 系统回收进程后要还原的 UI 状态 | 在宿主的保存状态机制内用 `rememberSaveable`、合适的 `Saver`、版本支持的 `rememberSerializable`，或 ViewModel 的 `SavedStateHandle`。保存输入、选择 ID、滚动位置等最小数据，恢复时按 ID 重新获取较大数据。 |
| 用户主动关闭后仍应存在的业务数据 | 写入仓库的持久化存储，进入页面时重建 UI。 |

检查框架是否已经为组件提供可保存的 `remember…State`，并验证切换项目、旋转与进程重建的期望。用户关闭任务与系统在后台重建任务具有不同的恢复条件。[状态存活期](https://developer.android.com/develop/ui/compose/state-lifespans) · [保存 UI 状态](https://developer.android.com/develop/ui/compose/state-saving) · [组合实例身份](https://developer.android.com/develop/ui/compose/lifecycle)

## 按触发者选副作用 API

| 行为 | 写法 | 复核问题 |
| --- | --- | --- |
| 某对象进入组合时启动挂起工作 | `LaunchedEffect(id)` | 换对象应取消旧任务吗？把应触发重启的对象或 ID 纳入键。离开该位置会取消。 |
| 用户点击后滚动、播放过渡或显示 Snackbar | 在组合中获取 `rememberCoroutineScope()`，在事件回调中 `launch` | 工作应否在该界面消失后继续？需要继续的业务操作由更长寿命的所有者执行。 |
| 延时或长期监听仍要调用最新 lambda | `rememberUpdatedState(onTimeout)` | 回调更新应只换回调，还是应重新计时？常量 effect 键只表示与此组合位置同寿命。 |
| 注册监听、绑定资源并在离开时解绑 | `DisposableEffect(owner)` 配对 `onDispose` | owner 变化时能否解绑旧实例？资源需要在后台暂停时还要接 Android Lifecycle。 |
| 成功应用组合结果后把值发布给非 Compose 对象 | `SideEffect` | 重复发布应安全；一次性用户动作由其事件驱动。 |
| 外部数据源转换成 Compose 状态 | `produceState`，非挂起订阅可用 `awaitDispose` | 是否已有库适配器？键和清理是否覆盖数据源替换？ |
| 协程观察 snapshot 读取并产生 Flow | `snapshotFlow { … }` | 结果变为不同值时发射。需要逐个处理每次点击的场景直接处理事件。 |

例如，详情页从订单 A 切到 B 时，依赖订单的加载应随身份切换；倒计时期间更新完成回调，若产品要求继续计时，则保留 effect、更新它读取的回调。组合存活和 Android 处于前台也可能不同。[副作用 API、键与协程](https://developer.android.com/develop/ui/compose/side-effects) · [Android 生命周期](https://developer.android.com/topic/libraries/architecture/lifecycle)

## 优化前先确定改变的频率和阶段

- 昂贵计算优先在数据层完成，或在 UI 用随真实输入失效的 `remember` 缓存。便宜的派生表达式可直接计算。持续滚动但只需知道“是否越过第一项”时，可过滤中间变化。Runtime 1.13 起 `computedStateOf` 适合此类便宜的阈值计算；`derivedStateOf` 适合需缓存计算结果的情况，旧版也可用于阈值。记住派生状态时以可能替换的状态持有对象为键，避免每个滚动值都创建新派生对象。[性能最佳实践](https://developer.android.com/develop/ui/compose/performance/bestpractices) · [Compose 1.13 变更](https://developer.android.com/blog/posts/jetpack-compose-november-2026-release)
- 在使用值的最晚阶段读取它。只影响位置时可选 `Modifier.offset { … }` 的布局回调；只影响绘制时可在绘制 lambda 内读取。在组合中将值写回到先前已读取的位置可能引起反复重组。用 release 优化构建、追踪或 Macrobenchmark 比较用户操作的耗时；Layout Inspector 的计数用于定位。[Compose 阶段](https://developer.android.com/develop/ui/compose/phases) · [性能最佳实践](https://developer.android.com/develop/ui/compose/performance/bestpractices) · [定位稳定性问题](https://developer.android.com/develop/ui/compose/performance/stability/diagnose)
- Kotlin 2.0.20 起 strong skipping 默认启用。可重启函数即使带不稳定参数也可以被跳过；不稳定参数按实例身份比较，稳定参数按相等性比较。只有实现能兑现契约时才写 `@Stable`、`@Immutable`；`List<T>` 的只读接口无法保证背后集合或其元素深度不可变。[Strong skipping](https://developer.android.com/develop/ui/compose/performance/stability/strongskipping) · [修正稳定性](https://developer.android.com/develop/ui/compose/performance/stability/fix)
