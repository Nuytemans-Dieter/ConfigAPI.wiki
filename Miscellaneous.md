# Miscellaneous

## The Logger class
`Logger` has mainly been created for internal use only, but access has been made public in case you want to use it (although it **is** easier and better to create your own class for this). It is a class whose methods are all static and they are **solely** used for logging to the console.
We'll send a console message with each method in this class.

### Logger#sendToConsole()
`Logger#sendToConsole` will log a message to the console and make it look like it came from your plugin. You will have to provide your plugin as a parameter (which is why it is better to handle logging yourself).
``` Java
Logger.sendToConsole("Your message here!", myPlugin);
```
Output:
```
[Server thread/INFO]: [yourPlugin] Your message here!
```
Sending a colored message is possible as well (see [ChatColor](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/ChatColor.html)). The code below will send a green message to the console (the prefix will still just be white). The output will be the same as above, but colored.
``` Java
ChatColor color = ChatColor.GREEN;
Logger.sendToConsole("Your message here!", myPlugin, color);
```
### Logger#log()
When using `Logger#log(String msg)`, **`ConfigAPI`** will send a plain message to the console (so it will **not** look like it came from your plugin).
``` Java
Logger.log("Your message here!");
```
Output:
```
[Server thread/INFO]: [ConfigAPI] Your message here!
```

[Go back](https://github.com/Nuytemans-Dieter/ConfigAPI/wiki/Custom-Settings) or ~~[continue]()~~ Nope, that's it for now!