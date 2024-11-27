# Events
Here's a complete list of all in-game events that can be handled with scripts. Name of the event is always provided in argument `0` which can be used in script. Most of events also provide additional arguments.

## PlayerJoined
### Arguments
1. New player's id number 
2. New player's displayed nickname

## PlayerLeft
### Arguments
1. Leaving player's id number
2. Leaving player's displayed nickname

## PlayerBanned
### Arguments
1. Banned player's displayed nickname
2. Provided ban reason

## PlayerKicked
### Arguments
1. Kicked player's id number
2. Kicked player's displayed nickname
3. Provided kick reason

## PlayerCheaterReport
### Arguments
1. Reporter's id number
2. Reporter's displayed nickname
3. Cheater's id number
4. Cheater's displayed nickname
5. Provided reason

## PlayerChangeRole
### Arguments
1. Player's id number
2. Player's displayed nickname
3. Old role name
4. New role name
5. Change reason

## PlayerPreauth
### Arguments
1. New player's region.

## PlayerGetGroup
### Arguments
1. Player's user id.
2. Player's badge text.

## PlayerReport
### Arguments
1. Reporter's id number
2. Reporter's displayed nickname
3. Target player's id number
4. Target player's displayed nickname
5. Provided reason

## RagdollSpawn
### Arguments
1. Player's id number 
2. Player's displayed nickname

## PlayerMuted
### Arguments
1. Issuer's id number
2. Issuer's displayed nickname
3. Muted player's id number
4. Muted player's displayed nickname

## PlayerUnmuted
### Arguments
1. Issuer's id number
2. Issuer's displayed nickname
3. Unmuted player's id number
4. Unmuted player's displayed nickname

## PlayerCheckReservedSlot
### Arguments
1. Player's user id.
2. Has reserved slot boolean.

## PlayerDeath
### Arguments
1. Killed player's id number 
2. Killed player's displayed nickname
3. Attacker's id number (only when player was killed by other player)
4. Attacker's displayed nickname (only when player was killed by other player)

## PlayerChangeSpectator
### Arguments
1. Spectator's id number 
2. Spectator's displayed nickname
3. New target's id number 
4. New target's displayed nickname
5. Previous target's id number (only when spectator was spectating someone already)
6. Previous target's displayed nickname (only when spectator was spectating someone already)

## PlayerEscape
### Arguments
1. Player's id number 
2. Player's displayed nickname
3. New role name

## PlayerHandcuff
### Arguments
1. Player's id number 
2. Player's displayed nickname
3. Handcuffed player's id number 
4. Handcuffed player's displayed nickname

## PlayerRemoveHandcuffs
### Arguments
1. Player's id number 
2. Player's displayed nickname
3. Handcuffed player's id number 
4. Handcuffed player's displayed nickname

## PlayerDamage
### Arguments
1. Player's id number 
2. Player's displayed nickname
3. Attacker's id number (only when player is damaged by other player)
4. Attacker's displayed nickname (only when player is damaged by other player)

## PlayerReceiveEffect
### Arguments
1. Player's id number 
2. Player's displayed nickname
3. Effect class (positive, negative etc.)
4. Effect intensity
5. Effect duration

## PlayerSpawn
### Arguments
1. Player's id number 
2. Player's displayed nickname
3. Role name

## PlayerEnterPocketDimension
### Arguments
1. Player's id number 
2. Player's displayed nickname

## PlayerExitPocketDimension
### Arguments
1. Player's id number 
2. Player's displayed nickname
3. Is successful boolean