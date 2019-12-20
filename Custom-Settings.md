# A guide on the Settings
Below, you can find a table that contains all settings, with their default value and a description.

| Setting name           | Default value | Description
| :--------------------- | :-----| :----
| doDebugLogging         | false | Allows debugging messages to be sent to troubleshoot a config file and the API usage. This is meant as a developer tool and logs a message when an issue occurs or certain actions are performed. The output is sent from `ConfigAPI` and not from your plugin
| reportMissingOptions   | true  | On each config file reload, report missing options to the console (useful for server owners). Missing options will include each of their default values and their paths
| reportRedundantOptions | false | On each config file reload, Report options which are in the live config but not in the default config (eg. a removed feature after an update)
| reportNewConfig        | true  | On each config file reload, report the action of copying a new config file if no live config exists. This check will **always** be performed, this setting only controls the logging.
| useColors              | true  | Choose whether console output should be coloured. Green for positive messages (copying a new config file) and red for error reports (like a missing option that has been found)
| autoLoadValues         | true  | Choose to load all config contents upon creating an instance. If you set this to false, you **must** use `ConfigAPI#reloadContents()` before retreiving any config option. Otherwise `ConfigAPI` will deem that path non-existant
| loadDefaults           | true  | Load default values (from the default config) where live config values are missing. This will make sure that all options you expect to be there, **will** be there.


## Getting a Settings instance
There are two ways to get an instance of `Settings`. It's possible to create a new object which will be initialized with all default values. Another way is to retreive the settings of a `ConfigAPI` instance which may contain changed settings.


### Creating a brand new Settings instance
`Settings` only has one constructor. All options will be set to their default value after this action. Reading or writing options will be discussed later.
``` Java
Settings mySettings = new Settings();
```


### Getting the Settings instance of a ConfigAPI Object
There is a method for retreiving a settings object: `ConfigAPI#getSettings()`. Of course, you would need to have a `ConfigAPI` instance first.
``` Java
Settings mySettings = config.getSettings();
```


## Getting and setting an option
`Settings` has dedicated methods for getting and setting options. The logic is simple: just add `get` or `set` to the option name (see [options table](#A-guide-on-the-Settings)). This approach is the least prone to errors. For example: we want check if `doDebugLogging` is enabled.
``` Java
boolean isEnabled = mySettings.getDoDebugLogging();
```
Setting follows the same logic:
``` Java
boolean setEnabled = true
mySettings.setDoDebugLogging( setEnabled );
```
Alternatively, there are two methods for getting and setting any option: `Settings#getSetting(String optionName)` and `Settings#setSetting(String optionName, boolean isEnabled)`. Where the String should be replaced by the name of the option (again, see [options table](#A-guide-on-the-Settings)) and the boolean should be substituted by whether or not you want to enable (true) or disable (false) the given option. For example: let's get and set `useColors`.

If you are getting a non-existant option, false will always be returned. And if you set a non-existant path, nothing will happen. In both cases, a logging message is sent (if you have `doDebugLogging` enabled).

**Note:** The capitalization of the String in this case does not matter as all characters will be made lowercase. This should prevent silly mistakes. I will keep using lowerCamelCase to improve readibility.
``` Java
boolean isEnabled = mySettings.getSetting("useColors");  // Get whether or not coloured logging is enabled
mySettings.setSetting("useColors", false);               // Disable coloured logging
```

There is also a way to set several options with one method call: `Settings#setSettings(Map<String, Boolean> newSettings)`.
In this `Map`, each key should be an option name while each value should be each setting (true/false). Every missing option in this `Map` will remain untouched so you can choose to only edit the fields you care about.
``` Java
Map<String, Boolean> options = new HashMap<String, Boolean>();  // Create an empty Map
options.add("loadDefaults", false);                             // Add an option
options.add("reportRedundantOptions", true);                    // Add another option
mySettings.setSettings( options );                              // Update both options in mySettings
```


## Getting a readout of all settings
This has no purpose besides testing but it is possible to output all settings of a `Settings` instance by using `Settings#printSettings()`. This will output a table containing all options with their current value to the console. This will also work if `doDebugLogging` is set to false.
``` Java
mySettings.printSettings();
```
The output will look like this:
``` console
[Server thread/INFO]: [ConfigAPI] |------------------------|-------|
[Server thread/INFO]: [ConfigAPI] | Setting name           | Value |
[Server thread/INFO]: [ConfigAPI] |------------------------|-------|
[Server thread/INFO]: [ConfigAPI] | dodebuglogging         | false |
[Server thread/INFO]: [ConfigAPI] | usecolors              | true  |
[Server thread/INFO]: [ConfigAPI] | autoloadvalues         | false |
[Server thread/INFO]: [ConfigAPI] | reportredundantoptions | true  |
[Server thread/INFO]: [ConfigAPI] | loaddefaults           | true  |
[Server thread/INFO]: [ConfigAPI] | reportmissingoptions   | true  |
[Server thread/INFO]: [ConfigAPI] | reportnewconfig        | true  |
[Server thread/INFO]: [ConfigAPI] |------------------------|-------|
```

## An example with the 'advanced' constructor of ConfigAPI
An instance of `ConfigAPI` will be created with custom `Settings` in the example below. It is assumed that this code is in an `onEnable()` method of a `JavaPlugin`.
``` Java
Settings mySettings = new Settings();  // Create an instance of Settings with default values
mySettings.setUseColors( false );      // Disable colors in logging messages
mySettings.setReportRedundantOptions( true ); // Enable the logging of redundant options

ConfigAPI myConfig = new ConfigAPI("myConfig.yml", mySettings, this);  // Create a ConfigAPI with our chosen settings
// Do your config reading here
```

[Go back](https://github.com/Nuytemans-Dieter/ConfigAPI/wiki/ConfigAPI-utility-methods) or [continue](https://github.com/Nuytemans-Dieter/ConfigAPI/wiki/Miscellaneous)