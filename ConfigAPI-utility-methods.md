# ConfigAPI utility methods
ConfigAPI supports several methods which may prove useful.

## Getting the name of the config file
If you need to know the config file name for a reason, ConfigAPI has you covered!
``` Java
String fileName = config.getFileName();
```

## Report missing/redundant options to the console
Depending on your settings (our [next stop](https://github.com/Nuytemans-Dieter/ConfigAPI/wiki/Custom-Settings) in this Wiki), the output may slightly differ. By default, only the missing options will be printed so let's assume no tampering has been done with the settings just yet.
``` Java
config.reportMissingOptions();
```
If the server admin's configuration is completely valid, the console output will look similar to the one below.
``` console
[Server thread/INFO]: [yourPlugin] No missing options were found in exampleConfig.yml!
```
Let's assume we have a default config file with the following structure. But the live config does not contain these options (because they're new settings or an admin deleted them by accident).
``` yaml
also_subsection:
    subsection:
      some_name: true
does_this_wiki_rock: "Hell yeah!"
```
 If `some_name` and `does_this_wiki_rock` were missing, the output of `ConfigAPI#reportMissingOptions();` would be the following:
``` console
[Server thread/INFO]: [yourPlugin] Missing options have been found in exampleConfig.yml!
[Server thread/INFO]: [yourPlugin] Please add the missing options manually or delete this file and perform a reload (/bs reload)
[Server thread/INFO]: [yourPlugin] The default values will be used until then
[Server thread/INFO]: [yourPlugin] Missing option: 'some_name' in section 'subsection' in section 'also_subsection' with default value: true
[Server thread/INFO]: [yourPlugin] Missing option: 'does_this_wiki_rock' with default value: "Hell yeah!"
```

## Getting the missing options
If you are not satisfied with the way the missing options are reported or if you have other dark plans with these missing options, don't fear! It is possible to retreive a `Map<String, Object>` where the `String` is the path of the missing option and the `Object` is the default value.
```Java
Map<String,Object> missingOptions = config.getMissingOptions();
``` 
The code below is a very simple way of reporting the missing options to the console yourself. The code has been given some comments to clarify its intentions.
``` Java                  
if (missingOptions.size() > 0)
{
    ConsoleCommandSender console = Bukkit.getConsoleSender();  // Get the ConsoleCommandSender to log messages to the console
    String fileName = config.getFileName();                    // Get the name of this config file

    console.sendMessage("Missing options have been found in " + fileName);

    for (Map.Entry<String, Object> missing : missingOptions.entrySet())    // Loop through all missing options as an Entry where the key is the missing path and the Object is its default value
    {
        console.sendMessage("The path " + missing.getKey() + " is missing! Its default value is " + missing.getValue());
    }
}
```

## Reloading the config file
Perhaps you want to include a command that reloads your config files without the need of a server reload/restart. ConfigAPI has a built-in method to reload the contents of a config file. You will have to create the reload command yourself but the method to reload a ConfigAPI instance is as follows:
``` Java
config.reloadContents()
```
When performing this method, all settings will be loaded according to the `Settings`. You can learn all about these `Settings` on the next page.

[Go back](https://github.com/Nuytemans-Dieter/ConfigAPI/wiki/Getting-data) or [continue](https://github.com/Nuytemans-Dieter/ConfigAPI/wiki/Custom-Settings)