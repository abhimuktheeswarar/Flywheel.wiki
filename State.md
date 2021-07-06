```Kotlin
interface State
```
A state is like a container that represents the **current** state (i.e data) of an application or a screen or a particular feature. The `State` interface doesn't do anything itself but conveys the intention of your class to be used as a state.
```Kotlin
data class TodoListScreenState(
    val loading: Boolean = true,
    val todos: List<String>? = null,
    val error: Exception? = null,
)
```
### Rules of State
- Should be **immutable**. i.e, it should contain only immutable properties. We suggest using Kotlin's data classes.
- Should not contain any business logic.
- Should have default values for all properties, so that you can provide the initial state to `StateReserve`.

When you are defining your UI as a state, we recommended defining the properties of the state as simple and straightforward as possible. For example
```Kotlin
data class LoginScreenState(
    val loading: Boolean = true,
    val isVerificationInProgress: Boolean = false,
    val isUserSignedIn: Boolean = false,
    val error: Exception? = null,
) : State
```
For the above state, setting up the UI based on the state could be like this:
```Kotlin
fun setupViews(state: LoginScreenState) = with(state) {
    if (loading) {
        button.setBackgroundColor(Color.BLACK)
        button.isEnabled = false
    } else {
        button.isEnabled = true
        button.text = "SIGN IN"
    }

    if (isVerificationInProgress) {
        button.setBackgroundColor(Color.RED)
        button.isEnabled = false
        button.text = "VERIFYING"
    } else {
        button.isEnabled = true
    }

    if (error != null) {
        button.visibility = View.GONE
    }
}
```
If you notice, the representation of a button is dependent on multiple properties in a state. So basically we are doing some level of business logic in the UI layer, which is not recommended. An ideal state should like this:
```Kotlin
data class LoginScreenState(
    val loading: Boolean = true,
    val isVerificationInProgress: Boolean = false,
    val isUserSignedIn: Boolean = false,
    val buttonState: ButtonState = ButtonState(),
    val error: Exception? = null,
) {
    data class ButtonState(
        val text: String = "SIGN IN",
        val isEnabled: Boolean = false,
        val color: Color = Color.BLUE,
    ) : State
}

fun setupViews(state: LoginScreenState) = with(state) {
    buttonState.text = buttonState.text
    buttonState.isEnabled = buttonState.isEnabled
    buttonState.color = buttonState.color
}

```

### Updating state
The state can be updated only by a reducer.



