## Multiplatform
In common / shared module's `build.gradle.kts`
```Kotlin
kotlin {
  sourceSets {
      val commonMain by getting {
          dependencies {
              implementation("com.msabhi:flywheel:1.0.0-RC")
          }
      }
  }
}
```
Flywheel supports all the available platforms when used as a dependency for a Kotlin Multiplatform project, since the core of the Flywheel is defined in the common module itself, there are no platform-specific core implementations. Flywheel uses the multithreaded version of `kotlinx.coroutines`. Even though it is [production-ready](https://kotlinlang.org/docs/mobile/concurrency-and-coroutines.html#multithreaded-coroutines), care should be taken to handle threading properly in non-JVM platforms.
## Android

In app's `build.gradle.kts`
```Kotlin
dependencies {

    implementation("com.msabhi:flywheel:1.0.0-RC")
}
```

- We recommend using **Flywheel** with `ViewModel`.
- The `StateReserve` can be scoped to ViewModel's lifecycle. But, don't use the `viewModelScope`, since it uses `Dispatchers.Main`. Provide your own `CoroutineScope` that uses `Dispatchers.Default + SupervisorJob()` For ease of use, you can use the `getDefaultScope()` provided with  Flywheel.
- You should call `stateReserve.terminate()` in viewModels's `onCleared()`, which cancels the scope.
- Flywheel's `StatReserve` can also be used at the application level for use-cases like maintaining the user's authentication state, app configuration, etc...

Please check the provided sample counter app for a better understanding.
## JVM
Almost similar to `Android`. You can use **Flywheel** with any architecture that fits your application.
## Apple 
Usually Kotlin Multiplatform approach is used in combination with a Kotlin Multiplatform project where **Flywheel** will be added a common module's dependency. Flywheel can be used as a standalone framework with Apple platforms using `cocoapods` or `Swift Package Manager`.
Due to some issues with cocoapods gradle plugin, currently, we have not provided those. It will be provided soon.
## JavaScript
Though, we don't want to compete with `Redux`. **Flywheel** will be provided as a standalone `npm package` soon.
## Other platforms
Add **Flywheel** as a dependency to your common/shared module in your Kotlin Multiplatform project.

