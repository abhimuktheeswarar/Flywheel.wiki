The `StateReserve` holds the `State`.
```Kotlin
class StateReserve<S : State>(
    val config: StateReserveConfig,
    private val initialState: S,
    private val reduce: Reduce<S>,
    middlewares: List<Middleware<S>>?,
) {..}
```
[![StateReserve](https://raw.githubusercontent.com/wiki/abhimuktheeswarar/Flywheel/images/StateReserve.svg)](https://raw.githubusercontent.com/wiki/abhimuktheeswarar/Flywheel/images/StateReserve.svg)

Internally, the `StateReserve` contains a `StateMachine` which holds the current `State`. This `StateMachine` is based on the [actor model](https://en.wikipedia.org/wiki/Actor_model) which in turn is based on the concept of 

**"Do not communicate by sharing memory; instead, share memory by communicating."** 

The `StateReserve` uses `Channel` to communicate with the `StateMachine`.  By doing so, the `State` is confined to a particular `thread`, which satisfies the 1<sup>st</sup> rule **"Mutable state == 1 thread﻿"** and 2<sup>nd</sup> rule **"Immutable state == many threads"** in Kotlin Native Concurrency.

The `StateReserve` provides the `State` changes as a `Flow<State>`.

It has four functions:
- `dispatch(action: Action)` function, through which we send `Action`.
- `getState()` function provides access to `State` synchronously.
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

Unlike `Redux`, where the entire app has one store, the `StateReserve` can be scoped to the entire application, to a screen, to a particular feature or even we can define one app-level `StateReserve` and a `StateReserve` for each screen.
In `Android` and `Apple` platforms, we recommended having a `StateReserve` for each screen. Optionally, you can also have an app-level `StateReserve` for uses cases like managing a user's authentication state, configurations, etc. There is no restriction on how to scope the `StateReserve`. Make sure to call `terminate()` when the `StateReserve` is not required anymore.