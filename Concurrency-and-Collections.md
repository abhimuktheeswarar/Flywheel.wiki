Flywheel's state machine processes one `Action` at a time on a single coroutine, so the `State` itself can never be corrupted. But there is a subtle hazard that lives *above* the state machine: the **lost update**.

## The lost-update problem

A common pattern looks harmless:

1. A `SideEffect` reads the `State` (via `state()`, `awaitState()`, or an `actionStates` snapshot).
2. It computes a new collection from what it read — filtering, merging an API response, updating entries.
3. It dispatches an `Action` carrying the whole new collection, and the reducer replaces the one in the `State` with it.

With a single writer this is fine. With **concurrent** `SideEffect`s it silently loses data:

```
items = [1, 2, 3, 4, 5]
SideEffect A reads the snapshot, removes 2 and 4, dispatches UpdateItems([1, 3, 5])
SideEffect B reads the same snapshot, computes its change, dispatches UpdateItems([1, 2, 0, 4])
Reducer applies A: items = [1, 3, 5]
Reducer applies B: items = [1, 2, 0, 4]   ← A's removals are gone forever
```

Both actions carried values derived from the *same old snapshot*. The reducer applied them one at a time — correctly — but the second value had no knowledge of the first one's changes. Last writer wins; the other writer's work vanishes without an error.

**`awaitState()` does not prevent this.** It guarantees a fresh *read*, but both `SideEffect`s can await, receive the same fresh state, and still overwrite each other on the way back.

## The fix: dispatch the operation, not the result

Instead of sending "the items should become `[1, 3, 5]`" (a value computed from old information), send "**remove 2 and 4** from whatever the items are now" (an operation that is correct no matter what happened in between). Flywheel gives you two ways to do this.

### 1. `setState { }` — the primary fix

`setState` (available on `StateReserve` and `SideEffect`) wraps your transform in a `SetStateAction` and dispatches it through the normal action pipeline. When the state machine dequeues it, it applies the transform against the **current** `State` — not the snapshot you saw. Your transform is effectively a one-time anonymous reducer, so the rule "state can only be updated by a reducer" still holds.

```Kotlin
// SideEffect A — remove 2 and 4
setState("removeItems") { copy(items = items - setOf(2, 4)) }

// SideEffect B — its own change, computed independently
setState("applyEdits") { copy(items = items.map { if (it == 3) 0 else it }) }
```

Whichever order they arrive, the second transform runs against the state that already includes the first one's change. Nothing is lost.

Because `setState` rides the regular action queue, everything behaves as usual: FIFO ordering with `dispatch`, `Middleware` sees the `SetStateAction`, and it appears in the `actions` and `actionStates` flows. The optional `name` parameter makes the update identifiable in action logs.

**Rules for transforms:**
- Keep them **fast and pure** — no I/O, no heavy iteration, no side effects. They run on the state machine, so a slow transform delays every queued action.
- Do the heavy computation in the `SideEffect` *before* calling `setState`, then apply only the precomputed result:

```Kotlin
// Heavy work happens here, in the SideEffect, off the state machine
val updatedById = heavyProcessing(response)
// Only the cheap merge runs on the state machine, against the CURRENT state
setState("mergeItems") { copy(items = items.map { updatedById[it.id] ?: it }) }
```

- Write transforms defensively against concurrent edits: prefer key-based updates over index-based ones, and update-if-present rather than assuming an entry still exists.
- A throwing transform leaves the `State` unchanged — the same contract as a throwing reducer.

### 2. Delta actions — when the change should be a visible, typed action

Alternatively, model the operation as a regular `Action` carrying only the **delta**, and merge it in the reducer:

```Kotlin
sealed interface CollectionAction : Action {
    data class PutItems(val entries: Map<String, Int>) : CollectionAction   // delta
    data class RemoveItems(val keys: Set<String>) : CollectionAction        // delta
}

val reduce = reducerForAction<CollectionAction, CollectionState> { action, state ->
    when (action) {
        is PutItems -> state.copy(items = state.items + action.entries)
        is RemoveItems -> state.copy(items = state.items - action.keys)
        else -> state
    }
}
```

This is equally safe, and the change is self-describing in logs and easy to test. Choose deltas when the operation is part of your feature's vocabulary; choose `setState` for ad-hoc read-modify-write updates and for changes deltas can't express well (e.g. positional list edits computed against the current list).

## What about "no iteration in reducers"?

The real rule is: no **heavy** work on the state machine — no I/O, no processing of large payloads, nothing that makes queued actions wait. Applying a *precomputed* delta (`items + entries`, `items - keys`, a single-pass merge) is a cheap operation and is perfectly fine in a reducer or a `setState` transform. Compute *what* to change in the `SideEffect`; apply the change on the state machine.

## Semantic conflicts still exist

`setState` and delta actions guarantee no update is silently *lost*. They do not decide what two overlapping changes *mean* — if one `SideEffect` removes an item another one is updating, the second transform simply finds it absent and should handle that gracefully. That decision is inherent to concurrent edits and is the same one you would face writing both updates inside the reducer.
