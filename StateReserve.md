The `StateReserve` holds the `State`.
```Kotlin
class StateReserve<S : State>(
    val config: StateReserveConfig,
    private val initialState: S,
    private val reduce: Reduce<S>,
    middlewares: List<Middleware<S>>?,
) {..}
```

- The `StateReserve` provides the `State` changes as a `Flow<State>`.

It has three functions:
- `dispatch(action: Action)` function, through which we send `Action`.
- `getState()` function provides access to `State`.
- `awaitState()` suspend function provides the `State` after processing all the pending Actions through a `reducer`.
- `terminate()` cancels the scope of the `StateReserve`.

It also exposes the incoming `Action` as `Flow<Action>`. This `Flow<Action>` has two types:
- `hotActions` - Broadcasts the `Action` as soon as they reach the `dispatch` function, before the `Action` going through `Middleware` and `reduce`.
- `coldActions` - Broadcasts the `Action` after it passed through `Middleware` and `reduce` function. It will be broadcasted even if the `Action` doesn't change the `State`.

### StateReserveConfig
```Kotlin
class StateReserveConfig(
    val scope: CoroutineScope,
    val debugMode: Boolean,
    val ignoreDuplicateState: Boolean = true,
    val assertStateValues: Boolean = debugMode,
    val checkMutableState: Boolean = debugMode,
)
```
- `scope`: This is the scope for the `StateReserve` and its `SideEffect`(s). We recommend to provide a `CoroutineScope` with `Dispatchers.Default + SupervisorJob() + CoroutineExceptionHandler`.
- `debugMode`: If `true`, checks if the `reducer` is pure.
- `ignoreDuplicateState`: Set this to `false` only when using Flywheel as a direct dependency in non-JVM platforms where the `equals()` and `hashCode()` may not work with `Kotlin`. This issue happens when defining `State` in `Objective-C`.
- `assertStateValues`: Just in case if you want to do the reducer check even when debug mode is `false`.
- `checkMutableState`: Checks if the `State` is mutated.

Please note: `assertStateValues` and `checkMutableState` doesn't any check in non-JVM platforms.