# Getting data
This page continues where we ended with [getting started](https://github.com/Nuytemans-Dieter/ConfigAPI/wiki/Getting-started). Of course, copying a config file to the server does not satisfy our developer needs. We want to read the server owner's precious settings. ConfigAPI has default support for a few types (more might be added in the future) but pretty much any type can be retreived with a small workaround.

Keep in mind that path supports subsections by inserting a `.` between them. For example: `number: 5` is located in a section called `numbers`, you can acces it with the path `"numbers.number"`
## Contains
A basic `contains` check is supported. Simply execute the following:
``` Java
config.contains("update_notifier");
```
In our example, this will return `true`. Note that default values may be loaded where the live config has missing options. While using ConfigAPI, `contains()` will only return `false` if a non-existant path was provided so this should never happen.

## Get a String
Strings are supported and can easily be retreived. Note that this path must be set to a String. If this is not the case, or it does not exist, an empty String will be returned.
``` Java
config.getString("message_sleep");
```

## Get an int, double or long
Retreiving any of the primitive types above has been integrated as `getInt(String path)`, `getDouble(String path)` and `getLong(String path)`. If the type does not match or the path does not exist, `0` will be returned.
 ``` Java
config.getInt("max_players");
config.getDouble("max_players");
config.getLong("max_players");
```

## Get a boolean
This method is quite straightforward. But as always: the type must match and the path must exist. If an error occurs, `false` is returned.
 ``` Java
config.getBoolean("update_notifier");
```

## Get an ItemStack
The `ItemStack` class is quite important on Spigot servers so getting one from a config has been streamlined in a method. The same rules still apply (type must match & path must exist), otherwise `null` is returned.
 ``` Java
config.getItemStack("path_to_itemstack");
```

## Get any other type
You can easily get an `Object` by executing the method below. If the path does not exist, `null` is returned.
 ``` Java
Object value = config.getObject("path_to_itemstack");
```
If you want to get any other type, say a `Vector`, there is a way to convert the `Object`.
 ``` Java
Vector vector;
if (value instanceof Vector)  // Check if the retreived Object is a Vector
{
   vector = (Vector) value;    // Cast (convert) the retreived value to a Vector
} else {
    // Do something
}
```

[Go back](https://github.com/Nuytemans-Dieter/ConfigAPI/wiki/Getting-started) or [continue](https://github.com/Nuytemans-Dieter/ConfigAPI/wiki/ConfigAPI-utility-methods)