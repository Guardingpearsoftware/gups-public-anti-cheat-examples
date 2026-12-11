# Anti-Cheat - Examples

Example builds of a Unity 6 demo project protected with the GuardingPearSoftware Anti-Cheat. Each build shows one protection, so you can attack it with the usual cheat tools and see how the Anti-Cheat reacts.

> **Want this protection for your own game?** Get the Anti-Cheat here: **[guardingpearsoftware.com/product/anticheat](https://www.guardingpearsoftware.com/product/anticheat)**

## Builds

| Folder | Platform | Scripting backend | Protection shown | Try it with |
| --- | --- | --- | --- | --- |
| `Windows_IL2CPP_Memory` | Windows x64 | IL2CPP | Protected Memory | A memory scanner such as Cheat Engine |
| `Windows_IL2CPP_GameTime` | Windows x64 | IL2CPP | Protected Time (game time) | A speed hack such as the one in Cheat Engine |
| `Windows_IL2CPP_DeviceTime` | Windows x64 | IL2CPP | Protected Time (device time) | The Windows date and time settings |
| `Windows_IL2CPP_AutoClicker` | Windows x64 | IL2CPP | Protected Input | Any auto clicker tool |

### Memory

Values such as health or money normally sit in memory as plain numbers, where a memory scanner finds and overwrites them in seconds. The protected types (`ProtectedInt32`, `ProtectedFloat`, `ProtectedString`, ...) are drop-in replacements that keep the value encrypted in memory and notice when it is edited.

Attach a memory scanner to the running demo, then search for a value shown on screen and try to change it.

### GameTime

A speed hack makes the game run faster or slower than real time. `ProtectedTime` replaces `Time.deltaTime` and `Time.time`, detects the manipulation and keeps returning the real time while the attack is running.

Attach a speed hack to the running demo and change the speed.

### DeviceTime

Moving the device clock is a common way to skip timers, cooldowns and daily rewards. `ProtectedTime.UtcNow` replaces `DateTime.UtcNow` with a date that does not simply trust the device clock, and it detects when the clock was moved.

Change the Windows date or time while the demo is running.

### AutoClicker

An auto clicker presses a button far more often than a person can. Protected Input limits how often a button counts as pressed (10 clicks per second by default), so a real player loses nothing and an auto clicker gains nothing.

Point an auto clicker at the demo and compare the counted clicks with the clicks sent.

## Running the builds

Start `AntiCheat_6000.0_Pro.exe` in the build folder. All four folders contain an executable with the same name, so check the folder to know which demo you are running.

The builds are for Windows x64 and need no installation.
