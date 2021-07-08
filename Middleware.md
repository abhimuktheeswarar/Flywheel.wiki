```Kotlin
typealias Middleware<S> = (Dispatch, GetState<S>) -> (Dispatch) -> Dispatch
```
A middleware is a higher-order function that composes a dispatch function to return a new dispatch function. In simple words, `Middleware` lets you react to `Action` that yet to reach the actual `dispatch` function of a `StateReserve`.

The key feature of middleware is that it is composable. Multiple middlewares can be combined together, where each middleware requires no knowledge of what comes before or after it in the chain. `StateReserve` accepts a list of middlewares in its constructor. Please note, you can't add or remove a `Middleware` once it is provided to a `StateReserve`.

Unlike `Redux`, where the impure stuff like logging, IO tasks and any async tasks happen with the help of `Middleware` based concept `redux-thunk`, In Flywheel, those tasks are taken care of by `SideEffect`. So,  `Middleware` in Flywheel is optional.
### Use of Middleware(s)


