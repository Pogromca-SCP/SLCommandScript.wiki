# Iterable objects
This page describes all iterable object providers which are available by default. Each section describes a single object type. The description includes information about properties which can be accessed during iteration and what providers can be used to obtain objects of described type.
> [!NOTE]
> All names are case-insensitive!

> [!TIP]
> If helper commands are enabled, you can use `slcshelper iter` command to check iterable objects available on your server.
## Player
Represents a player connected to the server.
### Properties
| Name   | Description                                                      |
| ------ | ---------------------------------------------------------------- |
| name   | Displayable player nickname.                                     |
| id     | Player id number.                                                |
| team   | Name of the team the player is currently assigned to.            |
| role   | Name of the character/class player is currently playing as.      |
| roleid | Id number of the character/class player is currently playing as. |
### Providers
| Name            | Description                                          |
| --------------- | ---------------------------------------------------- |
| player          | Retrieves all players currently connected to server. |
| classd          | Retrieves all class-d players.                       |
| scientist       | Retrieves all scientist players.                     |
| mtf             | Retrieves all MTF players.                           |
| chaos           | Retrieves all CI players.                            |
| scp             | Retrieves all SCP players.                           |
| human           | Retrieves all human players.                         |
| tutorial        |Retrieves all tutorial players.                       |
| spectator       | Retrieves all spectator players.                     |
| alive_player    | Retrieves all currently alive players.               |
| disarmed_player | Retrieves all currently disarmed players.            |
## Room
Represents a named room in facility (ex. SCP-914 room).
### Properties
| Name   | Description                              |
| ------ | ---------------------------------------- |
| name   | Displayable room type name.              |
| id     | Room type id number.                     |
| zone   | Name of the zone the room is located in. |
### Providers
| Name         | Description                                          |
| ------------ | ---------------------------------------------------- |
| room         | Retrieves all named rooms in facility.               |
| lcz_room     | Retrieves all named rooms in Light Containment Zone. |
| hcz_room     | Retrieves all named rooms in Heavy Containment Zone. |
| ez_room      | Retrieves all named rooms in Entrance Zone.          |
| surface_room | Retrieves all named rooms on the surface.            |
## Plugin
Represents a plugin installed on the server.
### Properties
| Name    | Description            |
| ------- | ---------------------- |
| name    | Name of the plugin.    |
| version | Version of the plugin. |
### Providers
| Name          | Description                                    |
| ------------- | ---------------------------------------------- |
| plugin        | Retrieves all installed plugins.               |
## Enum
Enumerations define id values for different in-game objects.
### Properties
| Name  | Description       |
| ----- | ----------------- |
| id    | Numeric id value. |
### Providers
| Name   | Description                                      |
| ------ | ------------------------------------------------ |
| roleid | Contains ids of all playable characters/classes. |
| itemid | Contains ids of all in-game items.               |
## Range
Ranges are used to iterate over simple numbers.
### Properties
| Name | Description    |
| ---- | -------------- |
| i    | Numeric value. |
### Providers
To create a range type a starting index followed by `..` and an ending index (ex. `-3..4`). The syntax is always equivalent to `from..to` concept so a range with higher start than end will decrease its value during iteration.