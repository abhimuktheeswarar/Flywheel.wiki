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
This is how a `BaseSideEffect` is inside:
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

