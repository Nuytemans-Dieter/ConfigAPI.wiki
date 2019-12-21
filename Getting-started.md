# Getting started
## Installing the API
You can just download any version from the [versions folder](https://github.com/Nuytemans-Dieter/ConfigAPI/tree/master/versions) and ship it within your project. Make sure the scope of the module is set to `compile`. This project is completely open source ([see license](https://github.com/Nuytemans-Dieter/ConfigAPI/blob/master/LICENSE)) so feel free to make any changes and/or include it in a commercial project, no credits required.

After downloading any version, put the JAR file in your `external libraries`. Now you're ready to go!

## Creating a config file
Creating a config file is as easy as creating a new YAML (`.yml`) file in the `resources folder` of your project. The contents of an example config file (say `myConfig.yml`) can be found below. In the next steps, this config file will be copied over to the server.
``` YAML
# Whether the console should be notified of an available update
update_notifier: true

# Whether players are allowed to enter their bed
allow_sleep: false

# The max amount of players that are allowed to sleep simultaneously
max_players: 10

# Sent to a player that enters their bed
message_sleep: "Have a good night!"
```

## Copying the config file
You now have a config file in your `resources folder` but we want a server owner to be able to access it. That's why we will copy the config to the server. To make a clear difference from now on: with live config I mean the config file on the server which may or may not be edited by an admin and when I mention the default config, I'm talking about the one in the `resources folder` which contains all default values.

We will need one instance of ConfigAPI **for each config file**. There are two constructors but for now, we'll stick with the simpler one ([click here to see an 'advanced' example](https://github.com/Nuytemans-Dieter/ConfigAPI/wiki/Custom-Settings#an-example-with-the-advanced-constructor-of-configapi)). Two parameters are required: a String and a JavaPlugin.
1. The String should be the name of your config file (in our case `myConfig.yml`)
2. We will pass the main of our project as second parameter. This will help ConfigAPI find the right folder and any output will be sent from your plugin and not from ConfigAPI.

Let's assume that the code below is located in our `onEnable()` method in our Plugin's main.
``` Java
ConfigAPI config = new ConfigAPI("myConfig.yml", this);
```
By default `myConfig.yml` will be copied to the server by ConfigAPI's constructor if it isn't present yet (or anymore). However, it is also possible to do this manually. The method below will replace the live config by the default config IF it does **not** exist yet. If it does exist, nothing will happen.
``` Java
config.copyDefConfigIfNeeded();
```
Forcing an overwrite of the live config is also possible. Needless to say, all contents of the live config will be overwritten by those in the default config file.
``` Java
config.forceDefaultConfig();
```


[Go back](https://github.com/Nuytemans-Dieter/ConfigAPI/wiki) or [continue](https://github.com/Nuytemans-Dieter/ConfigAPI/wiki/Getting-data)