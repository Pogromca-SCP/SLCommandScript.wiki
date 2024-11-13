# Events
Here's a complete list of all in-game events that can be handled with scripts. 

## PlayerJoined
Triggered when a new player joins the game.

### Arguments
| Number | Value |
| 1 | New player's id number | 
| 2 | New player's displayed nickname |

## PlayerLeft
Triggered when a player leaves the game.

### Arguments
| Number | Value |
| 1 | Leaving player's id number | 
| 2 | Leaving player's displayed nickname |

## PlayerBanned
Triggered when a player is banned from the game.

### Arguments
| Number | Value |
| 1 | Banned player's displayed nickname | 
| 2 | Provided ban reason |

## PlayerKicked
Triggered when a player is kicked from the game.

### Arguments
| Number | Value |
| 1 | Kicked player's id number | 
| 2 | Kicked player's displayed nickname |
| 3 | Provided kick reason |

## PlayerCheaterReport
Triggered when a player reports a cheater.

### Arguments
| Number | Value |
| 1 | Reporter's id number | 
| 2 | Reporter's displayed nickname |
| 3 | Cheater's id number | 
| 4 | Cheater's displayed nickname |
| 5 | Provided reason |

## PlayerChangeRole
Triggered when a player role (playable class) is changed.

### Arguments
| Number | Value |
| 1 | Player's id number | 
| 2 | Player's displayed nickname |
| 3 | Old role |
| 4 | New role |
| 5 | Change reason |


[MORE EVENTS COMING SOON...]