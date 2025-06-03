# Iterable objects
This page describes all iterable object providers which are available by default. Each section describes a single object type. The description includes information about properties which can be accessed during iteration and what providers can be used to obtain objects of described type.
> [!NOTE]
> All names are case-insensitive!

> [!TIP]
> If helper commands are enabled, you can use `slcshelper iter` command to check iterable objects available on your server.

## 🗣️ Player
Represents a player connected to the server.

**Properties**
| Name   | Description                                                      | Added in |
| ------ | ---------------------------------------------------------------- | -------- |
| name   | Displayable player nickname.                                     | 1.0.0    |
| id     | Player id number.                                                | 1.0.0    |
| team   | Name of the team the player is currently assigned to.            | 1.0.0    |
| role   | Name of the character/class player is currently playing as.      | 1.0.0    |
| roleid | Id number of the character/class player is currently playing as. | 1.0.0    |

**Providers**
| Name            | Description                                          | Added in |
| --------------- | ---------------------------------------------------- | -------- |
| player          | Retrieves all players currently connected to server. | 1.0.0    |
| classd          | Retrieves all class-d players.                       | 1.0.0    |
| scientist       | Retrieves all scientist players.                     | 1.0.0    |
| mtf             | Retrieves all MTF players.                           | 1.0.0    |
| chaos           | Retrieves all CI players.                            | 1.0.0    |
| scp             | Retrieves all SCP players.                           | 1.0.0    |
| human           | Retrieves all human players.                         | 1.0.0    |
| tutorial        | Retrieves all tutorial players.                      | 1.0.0    |
| spectator       | Retrieves all spectator players.                     | 1.0.0    |
| alive_player    | Retrieves all currently alive players.               | 1.0.0    |
| disarmed_player | Retrieves all currently disarmed players.            | 1.0.0    |
| npc             | Retrieves all NPCs.                                  | 2.0.0    |
| dummy           | Retrieves all dummies.                               | 2.0.0    |

## 🧱 Room
Represents a named room in facility (ex. SCP-914 room).

**Properties**
| Name   | Description                              | Added in |
| ------ | ---------------------------------------- | -------- |
| name   | Displayable room type name.              | 1.0.0    |
| id     | Room type id number.                     | 1.0.0    |
| zone   | Name of the zone the room is located in. | 1.0.0    |
| shape  | Name of the room shape.                  | 2.0.0    |

**Legacy Properties**
| Name   | Description                              | Available in |
| ------ | ---------------------------------------- | ------------ |
| id     | Room type id number.                     | 1.0.0-1.0.2  |

**Providers**
| Name         | Description                                          | Added in |
| ------------ | ---------------------------------------------------- | -------- |
| room         | Retrieves all named rooms in facility.               | 1.0.0    |
| lcz_room     | Retrieves all named rooms in Light Containment Zone. | 1.0.0    |
| hcz_room     | Retrieves all named rooms in Heavy Containment Zone. | 1.0.0    |
| ez_room      | Retrieves all named rooms in Entrance Zone.          | 1.0.0    |
| surface_room | Retrieves all named rooms on the surface.            | 1.0.0    |

## 🔌 Plugin
Represents a plugin installed on the server.

**Properties**
| Name    | Description            | Added in |
| ------- | ---------------------- | -------- |
| name    | Name of the plugin.    | 1.0.0    |
| version | Version of the plugin. | 1.0.0    |

**Providers**
| Name           | Description                                    | Added in |
| -------------- | ---------------------------------------------- | -------- |
| plugin         | Retrieves all installed plugins.               | 1.0.0    |
| enabled_plugin | Retrieves all enabled plugins.                 | 2.0.0    |
| disable_plugin | Retrieves all disabled plugins.                | 2.0.0    |

## 📄 Enum
Enumerations define id values for different in-game objects.

**Properties**
| Name  | Description       | Added in |
| ----- | ----------------- | -------- |
| id    | Numeric id value. | 1.0.0    |

**Providers**
| Name   | Description                                      | Added in |
| ------ | ------------------------------------------------ | -------- |
| roleid | Contains ids of all playable characters/classes. | 1.0.0    |
| itemid | Contains ids of all in-game items.               | 1.0.0    |

## 🔢 Range
Ranges are used to iterate over simple numbers.

**Properties**
| Name | Description    | Added in |
| ---- | -------------- | -------- |
| i    | Numeric value. | 1.0.0    |

**Providers**

To create a range type a starting index followed by `..` and an ending index (ex. `-3..4`). The syntax is always equivalent to `from..to` concept so a range with higher start than end will decrease its value during iteration.