```Kotlin

typealias Reducer<A, S> = (A, S) -> S
```
A reducer is a **pure function** that takes the current `State` and an `Action` to compute a new `State`. In Flywheel, the reducer lives inside `StateReserve`.
```Kotlin
val reducer = reducerForAction<CounterAction, CounterState> { action, state ->
    with(state) {
        when (action) {
            is CounterAction.IncrementAction -> copy(counter = counter + 1)
            is CounterAction.DecrementAction -> copy(counter = counter - 1)
            is CounterAction.ResetAction -> copy(counter = 0)
            is CounterAction.ForceUpdateAction -> copy(counter = action.count)
            else -> state
        }
    }
}
```
There can be only one reducer associated with a `StateReserve`. However, we can combine multi reducers to create a root reducer.
By having multiple child reducers, we can have a better separation of concerns. Flywheel comes with two helper functions to combine multiple reducers.
```Kotlin
fun <S : State> combineReducers(vararg reducers: Reduce<S>): Reduce<S> =
    { action, state ->
        reducers.fold(state, { s, reducer ->
            reducer(action, s)
        })
    }
```
```Kotlin
operator fun <S> Reduce<S>.plus(other: Reduce<S>): Reduce<S> = { action, state ->
    other(action, this(action, state))
}
```
Example:
```Kotlin
val incrementReducer =
    reducerForAction<CounterAction.IncrementAction, CounterState> { _, state ->
        with(state) { copy(counter = counter + 1) }
    }

val decrementReducer =
    reducerForAction<CounterAction.DecrementAction, CounterState> { _, state ->
        with(state) { copy(counter = counter - 1) }
    }

val resetReducer = reducerForAction<CounterAction.ResetAction, CounterState> { _, state ->
    with(state) { copy(counter = 0) }
}
```
Using `combineReducers`
```Kotlin
val rootReducer = combineReducers(incrementReducer, decrementReducer, resetReducer)
```
Using `plus`
```Kotlin
val rootReducer = incrementReducer.plus(decrementReducer).plus(resetReducer)
```
If the number of actions that can update the state is less, you can just stick with one reducer.
### Rules of reducers
- A reducer should be a **pure function**. It means, reducer should only calculate the new state value based on the current `State` and `Action`.
- Reducers are not allowed to modify the existing state. Instead, they must make immutable updates, by copying the existing state and making changes to the copied values. (In `Kotlin` `data class` helps to achieve this with the `copy` function).
- They must not do any asynchronous logic or other "side effects" like sending analytics event or logging something. Doing so, it violates the rules of a **pure function**.
- Keep your reducers small by making use of `combineReducers` and `plus` helper functions.
- Ideally, avoid iterating over large collections in a reducer, since it makes other actions to wait for a longer period of time in the queue. Do the heavy computation in a `SideEffect` — but do **not** dispatch the resulting full collection to replace the one in the `State`. When more than one `SideEffect` can update the same collection, full replacement silently loses concurrent updates (last writer wins). Instead, dispatch the **change**: use `setState { }` (a transform applied against the current `State`) or a delta `Action` (e.g. `AddMoviesAction(newMovies)` merged in the reducer with `state.movies + action.newMovies`). Applying a precomputed delta in a reducer or transform is a cheap single pass and is perfectly fine. See [Concurrency and Collections](https://github.com/abhimuktheeswarar/Flywheel/wiki/Concurrency-and-Collections) for details.

