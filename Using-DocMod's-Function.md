# Math
## Convert seconds to ticks
There is a class in DocMod who allow you to convert seconds into ticks. Useful for cooldown for instance.
Seconds must be an Integer value.
```java
DMMath.convertSecondsToTicks(<seconds>);
```

***

# Developer
## Check if you're running in dev mode / in a dev environement
DocMod have a `LaunchUtils` class like in his name, is a util class when launching the game.
There is a function that allow you to detect if the game is running in dev mode / in a dev environement -> the function is a boolean value.
Useful sometimes for dev who want to make special things in their mod/addon/etc...
```java
LaunchUtils.isRunningInDev()
```