# Kotlin Challenges

Kotlin challenges must adhere to this general format:

```kotlin
package packageName

fun List<String>.methodName(): String = mapIndexed { i, s -> i.toString() + s }.joinToString(", ")

fun main() {
  println(listOf("a"). methodName())
  println(listOf("a", "b", "c", "d"). methodName())
}
```

* *packageName* can be any valid Kotlin package name.
* *methodName* can be any valid Kotlin method name.
* Each `println()` will act as a separate input for the user. You can have as many as you want.
* Please adhere to the same order of declarations as described here.
