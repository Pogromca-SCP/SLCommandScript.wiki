# Events
Here's a complete list of all in-game events that can be handled with scripts. Name of the event is always provided in argument `0` which can be used in script. Most of events also provide additional arguments (they are listed below corresponding event names).

## PlayerJoined
1. New player's id number 
2. New player's displayed nickname

## PlayerLeft
1. Leaving player's id number
2. Leaving player's displayed nickname

## PlayerBanned
1. Banned player's displayed nickname
2. Provided ban reason

## PlayerKicked
1. Kicked player's id number
2. Kicked player's displayed nickname
3. Provided kick reason

## PlayerCheaterReport
1. Reporter's id number
2. Reporter's displayed nickname
3. Cheater's id number
4. Cheater's displayed nickname
5. Provided reason

## PlayerChangeRole
1. Player's id number
2. Player's displayed nickname
3. Old role name
4. New role name
5. Change reason

## PlayerPreauth
1. New player's region.

## PlayerGetGroup
1. Player's user id.
2. Player's badge text.

## PlayerReport
1. Reporter's id number
2. Reporter's displayed nickname
3. Target player's id number
4. Target player's displayed nickname
5. Provided reason

## RagdollSpawn
1. Player's id number 
2. Player's displayed nickname

## PlayerMuted
1. Issuer's id number
2. Issuer's displayed nickname
3. Muted player's id number
4. Muted player's displayed nickname

## PlayerUnmuted
1. Issuer's id number
2. Issuer's displayed nickname
3. Unmuted player's id number
4. Unmuted player's displayed nickname

## PlayerCheckReservedSlot
1. Player's user id.
2. Has reserved slot boolean.

## PlayerDeath
1. Killed player's id number 
2. Killed player's displayed nickname
3. Attacker's id number (only when player was killed by other player)
4. Attacker's displayed nickname (only when player was killed by other player)

## PlayerChangeSpectator
1. Spectator's id number 
2. Spectator's displayed nickname
3. New target's id number 
4. New target's displayed nickname
5. Previous target's id number (only when spectator was spectating someone already)
6. Previous target's displayed nickname (only when spectator was spectating someone already)

## PlayerEscape
1. Player's id number 
2. Player's displayed nickname
3. New role name

## PlayerHandcuff
1. Player's id number 
2. Player's displayed nickname
3. Handcuffed player's id number 
4. Handcuffed player's displayed nickname

## PlayerRemoveHandcuffs
1. Player's id number 
2. Player's displayed nickname
3. Handcuffed player's id number 
4. Handcuffed player's displayed nickname

## PlayerDamage
1. Player's id number 
2. Player's displayed nickname
3. Attacker's id number (only when player is damaged by other player)
4. Attacker's displayed nickname (only when player is damaged by other player)

## PlayerReceiveEffect
1. Player's id number 
2. Player's displayed nickname
3. Effect class (positive, negative etc.)
4. Effect intensity
5. Effect duration

## PlayerSpawn
1. Player's id number 
2. Player's displayed nickname
3. Role name

## PlayerEnterPocketDimension
1. Player's id number 
2. Player's displayed nickname

## PlayerExitPocketDimension
1. Player's id number 
2. Player's displayed nickname
3. Is successful boolean

## PlayerActivateGenerator
1. Player's id number
2. Player's displayed nickname

## PlayerUsingIntercom
1. Player's id number
2. Player's displayed nickname
3. Intercom state

## PlayerCloseGenerator
1. Player's id number
2. Player's displayed nickname

## PlayerDamagedShootingTarget
1. Player's id number
2. Player's displayed nickname
3. Damage amount

## PlayerDamagedWindow
1. Player's id number
2. Player's displayed nickname
3. Damage amount

## PlayerDeactivatedGenerator
1. Player's id number
2. Player's displayed nickname

## PlayerOpenGenerator
1. Player's id number
2. Player's displayed nickname

## PlayerInteractShootingTarget
1. Player's id number
2. Player's displayed nickname

## PlayerInteractLocker
1. Player's id number
2. Player's displayed nickname

## PlayerInteractElevator
1. Player's id number
2. Player's displayed nickname

## PlayerUnlockGenerator
1. Player's id number
2. Player's displayed nickname

## PlayerInteractDoor
1. Player's id number
2. Player's displayed nickname

## PlayerInteractGenerator
1. Player's id number
2. Player's displayed nickname

## PlayerAimWeapon
1. Is aiming boolean
2. Item type name
3. Player's id number
4. Player's displayed nickname

## PlayerDryfireWeapon
1. Item type name
2. Player's id number
3. Player's displayed nickname

## PlayerReloadWeapon
1. Item type name
2. Player's id number
3. Player's displayed nickname

## PlayerShotWeapon
1. Item type name
2. Player's id number
3. Player's displayed nickname

## PlayerUnloadWeapon
1. Item type name
2. Player's id number
3. Player's displayed nickname

## PlayerCancelUsingItem
1. Item type name
2. Player's id number
3. Player's displayed nickname

## PlayerChangeItem
1. Player's id number
2. Player's displayed nickname

## PlayerDropAmmo
1. Player's id number
2. Player's displayed nickname
3. Item type name
4. Amount of dropped ammo

## PlayerDropItem
1. Player's id number
2. Player's displayed nickname
3. Item type name

## PlayerDroppedAmmo
1. Player's id number
2. Player's displayed nickname
3. Item type name
4. Amount of dropped ammo

## PlayerDropedpItem
1. Player's id number
2. Player's displayed nickname
3. Item type name

## PlayerPickupAmmo
1. Player's id number
2. Player's displayed nickname
3. Item type name

## PlayerPickupArmor
1. Player's id number
2. Player's displayed nickname
3. Item type name

## PlayerPickupScp330
1. Player's id number
2. Player's displayed nickname
3. Item type name

## PlayerSearchPickup
1. Player's id number
2. Player's displayed nickname
3. Item type name

## PlayerSearchedPickup
1. Player's id number
2. Player's displayed nickname
3. Item type name

## PlayerThrowItem
1. Player's id number
2. Player's displayed nickname
3. Item type name

## PlayerToggleFlashlight
1. Player's id number
2. Player's displayed nickname
3. Is toggled boolean

## PlayerUsedItem
1. Player's id number
2. Player's displayed nickname
3. Item type name

## PlayerUseHotkey
1. Player's id number
2. Player's displayed nickname
3. Action name

## PlayerUseItem
1. Player's id number
2. Player's displayed nickname
3. Item type name

## PlayerInteractScp330
1. Player's id number
2. Player's displayed nickname

## PlayerThrowProjectile
1. Player's id number
2. Player's displayed nickname
3. Item type name

## PlayerPreCoinFlip
1. Player's id number
2. Player's displayed nickname

## PlayerCoinFlip
1. Player's id number
2. Player's displayed nickname
3. Is tails boolean

## PlayerChangeRadioRange
1. Player's id number
2. Player's displayed nickname
3. Selected radio range level

## PlayerRadioToggle
1. New state boolean
2. Player's id number
3. Player's displayed nickname

## PlayerUsingRadio
1. Player's id number
2. Player's displayed nickname

## LczDecontaminationStart

## LczDecontaminationAnnouncement
1. Announcement id number

## MapGenerated

## GrenadeExploded
1. Item type name

## ItemSpawned
1. Item type name

## GeneratorActivated

## PlaceBlood
1. Player's id number
2. Player's displayed nickname

## PlaceBulletHole

## RoundEnd
1. Leading team name

## RoundRestart

## RoundStart

## WaitingForPlayers

## TeamRespawnSelected
1. Spawned team name

## TeamRespawn
1. Spawned team name
2. Next wave max size

## RoundEndConditionsCheck

## WarheadStart
1. Player's id number
2. Player's displayed nickname

## WarheadStop
1. Player's id number
2. Player's displayed nickname

## WarheadDetonation

## PlayerGameConsoleCommand
1. Player's id number
2. Player's displayed nickname
3. Executed command

## RemoteAdminCommand
1. Executed commmand

## ConsoleCommand
1. Executed command

## RemoteAdminCommandExecuted
1. Executed command

## PlayerGameConsoleCommandExecuted
1. Player's id number
2. Player's displayed nickname
3. Executed command

## ConsoleCommandExecuted
1. Executed command

## CassieAnnouncesScpTermination
1. Player role name
2. CASSIE announcement