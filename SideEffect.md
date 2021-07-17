```Kotlin
interface SideEffect {
    fun handle(action: Action)
}
```
`SideEffect` is the place where all impure stuff goes. i.e `SideEffect` are the place to make API calls, DB changes, logging, etc...
 You can think of a `SideEffect` as a use case in a clean architecture. `SideEffect` listen to actions from `StateReserve`. Multiple SideEffects can be associated with a single `StateReserve`. But, each `SideEffect` can only listen for actions from a single `StateReserve`.
From `SideEffect`, we can access the current state of the `StateReserve`.
```Kotlin
class GetMoviesSideEffect(
    private val moviesRepository: MoviesRepository,
    private val stateReserve: StateReserve<MovieScreenState>,
    private val scope: CoroutineScope,
) : SideEffect {

    override fun handle(action: Action) {
        if (action is MovieAction.GetMoviesAction && stateReserve.state().movies.isEmpty()) {
            scope.launch {
                moviesRepository.getMovies().fold(
                    { movies -> stateReserve.dispatch(MovieAction.MoviesLoadedAction(movies)) },
                    { error -> stateReserve.dispatch(MovieAction.ErrorLoadingMoviesAction(error)) }
                )
            }
        }
    }
}
```
### Actual SideEffect
You don't have to implement the `SideEffect` interface directly. Instead, we recommend extending your `SideEffect` class from any of the following classes:
1. `BaseSideEffectHot`
2. `BaseSideEffectCold`
3. `BaseSideEffectHotCold`

Basically, the above `SideEffect` classes provide some helper functions to ease your implementation.
This is how a `BaseSideEffect` looks inside:
```Kotlin
abstract class BaseSideEffect(
    private val stateReserve: StateReserve<*>,
    protected val dispatchers: DispatcherProvider,
) : SideEffect {

    protected val TAG: String = this::class.simpleName ?: "SideEffect"
    protected val scope: CoroutineScope = stateReserve.config.scope

    init {
        stateReserve.actions.onEach(::handle).launchIn(scope)
    }

    fun dispatch(action: Action) {
        stateReserve.dispatch(action)
    }
    
    fun <S : State> state(): S = stateReserve.state() as S
    
    suspend fun <S : State> awaitState(): S = stateReserve.awaitState() as S
}
```
### Hot vs Cold SideEffect
`StateReserve` exposes two types of `Action` flows. `hotActions` and `coldActions`.
- `hotActions` are emitted as soon as an `Action` reaches the `dispatch` function and yet to pass through a reducer.
- `coldActions` are emitted after an `Action` has passed through a reducer.

The other difference between the two is that:
- If you are listening to `hotActions` and want to access the current state using the `state()` function, you will get the `State` that was not yet updated by the `Action` you are listening to. This is useful when you are listening for Navigation-related actions where we don't want to wait till the `Action` is passed through a reducer.
- If you want to react to an `Action` after they passed through a reducer, you can listen to `coldActions`. When you access the `state()` function, you will get the `State` that was updated because of this `Action`.
### How to choose between the Hot & Cold?
- If you want to react to an `Action` immediately and not based upon a particular `State`, you can use `BaseSideEffectHot`.
  - Example: Navigation-related use cases.
- For things, that rely on a particular `State` and okay to wait till the `Action` passed through a reducer, you can use `BaseSideEffectCold`.
  - Example: IO related tasks, where you might want to check if that data already exists in the current state before doing any API calls.

### What if you want to do wait till all the Actions are passed through a reducer to get the updated State?
For this, you can use the `awaitState()` suspend function. This will provide you with the `State` which is guaranteed to be updated by all the previous actions passed through a reducer. This is useful when your task relies on a particular `State`. For example: If you want to compare the current `State` vs the `State` after the action has passed through a reducer, you can listen to `hotActions` using `BaseSideEffectHot` and get the current state using `state()` and use the `awaitState()` suspend function to get the updated state to do the comparison.

By default, `SideEffect` listen for `Action` and do something. But, if you want your `SideEffect` to do something based on `State` changes, you can collect the `Flow<State>` instead of `Flow<Action>`.
