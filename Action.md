```Kotlin
interface Action
```
An action represents what we want to do, what we want to achieve. Actions are the only way to update the state. An `Action` can be triggered by the user on clicking a button in the UI, from a `SideEffect`, `Middleware`.
```Kotlin
sealed interface MovieAction : Action {

    object GetMoviesAction : MovieAction
    
    data class MoviesLoadedAction(val movies: List<Movie>) : MovieAction
    
    data class ErrorLoadingMoviesAction(val error: Exception) : MovieAction
    
}
```
When we say, everything is via actions