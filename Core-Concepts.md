The state holds the data of our app. For example, the state of a counter app might look like this:

```Kotlin
data class CounterState(val counter: Int = 0) : State
```

To change something in the state, you need to dispatch an action. Here are a few example actions:

```Kotlin
sealed interface CounterAction : Action {

    object IncrementAction : CounterAction

    object DecrementAction : CounterAction
}
```
Actions are the inputs to the Flywheel. The state can be changed only by an action. To tie state and actions together, we write a function called a reducer. It’s just a pure function that takes action and state as arguments and returns the next state of the app.

```Kotlin
val reducer = reducerForAction<CounterAction, CounterState> { action, state ->
    with(state) {
        when (action) {
            is CounterAction.IncrementAction -> copy(counter = counter + 1)
            is CounterAction.DecrementAction -> copy(counter = counter - 1)
            is CounterAction.ResetAction -> copy(counter = 0)
            is CounterAction.ForceUpdateAction -> copy(counter = action.count)
        }
    }
}
```
This is the basic idea of Flywheel.



