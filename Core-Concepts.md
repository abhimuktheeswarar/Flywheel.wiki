The state holds the data of our app. For example, the state of a counter app might look like this:

```Kotlin
data class CounterState(val counter: Int = 0) : State
```

To change something in the state, you need to dispatch an `Action`. Here are a few example actions:

```Kotlin
sealed interface CounterAction : Action {

    object IncrementAction : CounterAction

    object DecrementAction : CounterAction
}
```
Actions are the inputs to the Flywheel. The state can be changed only by an action. To tie state and actions together, we write a function called a `reducer`. It’s just a pure function that takes action and state as arguments and returns the next state of the app.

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

To tie all this together, we have `StateReserve`. A StateReserve holds the state and the reducer function. It receives the actions and updates the state using the reducer.

```Kotlin
val stateReserve = StateReserve(initialState = CounterState(), reduce = reducer)
```

To handle async tasks, we have SideEffects. `SideEffect` listens to actions from StateReserve. Through `SideEffect`, we can listen for particular actions and do something like fetching data from the network and in turn, can dispatch another action to the StateReserve to update the state.

```Kotlin
class GetItemsSideEffect(private val repository: Repository, stateReserve: StateReserve<*>) : BaseSideEffect(stateReserve) {

    override fun handle(action: Action) {
        when (action) {
            is GetItemsAction -> {
                if (state<ItemsState>().items.isEmpty()) {
                    getItemsFromNetwork()
                }
            }
        }
    }

    fun getItemsFromNetwork() {
        scope.launch { 
          val items = repository.getItems()
          dispatch(UpdateItemsAction(items)) 
        }
    }
}
```


