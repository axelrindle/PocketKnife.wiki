You need to register your commands to the server to be able to execute them. This can be done by calling `PocketCommand.register()` with an instance of your command as a parameter.

Please note that you should only do this for **top-level commands**, not for sub-commands. Sub-commands are not directly registered to the server, but rather called by the `PocketCommand` class itself.

## Example

```kotlin
class MyPlugin : JavaPlugin() {

  override fun onEnable() {

    // ...

    // register commands
    PocketCommand.register(this, MyCommand())

    // ...
  }
}
```
