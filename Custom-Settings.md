## TBA: A guide on the Settings
A guide will be added soon. But you can find a table that describes each setting below.

| Setting name           | Default value | Description
| :--------------------- | :-----| :----
| doDebugLogging         | false | Allows debugging messages to be sent to troubleshoot a config file and the API usage. This is meant as a developer tool and logs a message when an issue occurs
| reportMissingOptions   | true  | On each config file reload, report missing options to the console (useful for server owners)
| reportRedundantOptions | false | On each config file reload, Report options which are in the live config but not in the default config
| reportNewConfig        | true  | On each config file reload, report the action of copying a new config file
| useColors              | true  | Choose whether console output should be coloured
| autoLoadValues         | true  | Choose to load all config contents upon creating an instance. Setting this to false will be slightly more performant if other settings need to be set first.
| loadDefaults           | true  | Load default values (from the default config) where live config values are missing

[Go back](https://github.com/Nuytemans-Dieter/ConfigAPI/wiki/ConfigAPI-utility-methods) or [continue]()