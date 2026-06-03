# Events
Here's a complete list of all in-game events that can be handled with scripts. Name of the event is always provided in argument `0` which can be used in script. Most of events also provide additional arguments (they are listed below corresponding event names).

**PlayerJoin**
1. New player's id number
2. New player's displayed nickname

> [!IMPORTANT]
> Before version `2.0.0` this event was named `PlayerJoined`.

**PlayerLeave**
1. Leaving player's id number
2. Leaving player's displayed nickname

> [!IMPORTANT]
> Before version `2.0.0` this event was named `PlayerLeft`.

**PlayerBan**
1. Banned player's id number
2. Banned player's displayed nickname
3. Provided ban reason

> [!IMPORTANT]
> Before version `2.0.0` this event was named `PlayerBanned`.

**PlayerKick**
1. Kicked player's id number
2. Kicked player's displayed nickname
3. Provided kick reason

> [!IMPORTANT]
> Before version `2.0.0` this event was named `PlayerKicked`.

**PlayerCheaterReport**
1. Cheater's id number
2. Cheater's displayed nickname
3. Provided reason

**PlayerChangeRole**
1. Player's id number
2. Player's displayed nickname
3. Old role name
4. New role name
5. Change reason

**PlayerPreauth**
1. New player's region.

**PlayerGetGroup**
1. Player's user id.
2. Player's badge text.

**PlayerReport**
1. Target player's id number
2. Target player's displayed nickname
3. Provided reason

**RagdollSpawn**
1. Player's id number 
2. Player's displayed nickname
3. Spawned ragdoll's role id `introduced in version 2.0.0`

**PlayerMute**
1. Issuer's id number
2. Issuer's displayed nickname
3. Muted player's id number
4. Muted player's displayed nickname
5. Is intercom mute boolean `introduced in version 2.0.0`

> [!IMPORTANT]
> Before version `2.0.0` this event was named `PlayerMuted`.

**PlayerUnmute**
1. Issuer's id number
2. Issuer's displayed nickname
3. Unmuted player's id number
4. Unmuted player's displayed nickname
5. Is intercom mute boolean `introduced in version 2.0.0`

> [!IMPORTANT]
> Before version `2.0.0` this event was named `PlayerUnmuted`.

**PlayerToggleNoclip** `introduced in version 2.0.0`
1. Player's id number
2. Player's displayed nickname
3. Is nocliplling boolean

**PlayerChangeNickname** `introduced in version 2.0.0`
1. Player's id number
2. Player's displayed nickname
3. Old nickname
4. New nickname

**PlayerValidateVisibility** `introduced in version 2.0.0`
1. Player's id number
2. Player's displayed nickname
3. Target player's id number
4. Target player's displayed nickname
5. Is visible boolean

**PlayerDeath**
1. Killed player's id number 
2. Killed player's displayed nickname
3. Attacker's id number (only when player was killed by other player)
4. Attacker's displayed nickname (only when player was killed by other player)

**PlayerChangeSpectator**
1. Spectator's id number 
2. Spectator's displayed nickname
3. New target's id number 
4. New target's displayed nickname
5. Previous target's id number (only when spectator was spectating someone already)
6. Previous target's displayed nickname (only when spectator was spectating someone already)

**PlayerEscape**
1. Player's id number 
2. Player's displayed nickname
3. New role name
4. Escape scenario type name `introduced in version 2.0.0`
5. Old role name `introduced in version 2.2.0`

**PlayerDamage**
1. Player's id number 
2. Player's displayed nickname
3. Attacker's id number (only when player is damaged by other player)
4. Attacker's displayed nickname (only when player is damaged by other player)

**PlayerUpdateEffect**
1. Player's id number 
2. Player's displayed nickname
3. Effect class (positive, negative etc.)
4. Effect intensity
5. Effect duration

> [!IMPORTANT]
> Before version `2.0.0` this event was named `PlayerReceiveEffect`.

**PlayerSpawn**
1. Player's id number 
2. Player's displayed nickname
3. Role name
4. Spawn point was used boolean `introduced in version 2.0.0`

**PlayerEnterPocketDimension**
1. Player's id number 
2. Player's displayed nickname

**PlayerExitPocketDimension**
1. Player's id number 
2. Player's displayed nickname
3. Is successful boolean

**PlayerHandcuff**
1. Player's id number 
2. Player's displayed nickname
3. Handcuffed player's id number 
4. Handcuffed player's displayed nickname

**PlayerRemoveHandcuffs**
1. Player's id number 
2. Player's displayed nickname
3. Handcuffed player's id number 
4. Handcuffed player's displayed nickname

**PlayerActivateGenerator**
1. Player's id number
2. Player's displayed nickname

**PlayerUseIntercom**
1. Player's id number
2. Player's displayed nickname
3. Intercom state

> [!IMPORTANT]
> Before version `2.0.0` this event was named `PlayerUsingIntercom`.

**PlayerCloseGenerator**
1. Player's id number
2. Player's displayed nickname

**PlayerDamageShootingTarget**
1. Player's id number
2. Player's displayed nickname

**PlayerDamageWindow**
1. Player's id number
2. Player's displayed nickname

**PlayerDeactivateGenerator**
1. Player's id number
2. Player's displayed nickname

> [!IMPORTANT]
> Before version `2.0.0` this event was named `PlayerDeactivatedGenerator`.

**PlayerOpenGenerator**
1. Player's id number
2. Player's displayed nickname

**PlayerInteractShootingTarget**
1. Player's id number
2. Player's displayed nickname

**PlayerInteractLocker**
1. Player's id number
2. Player's displayed nickname
3. Can open boolean `introduced in version 2.0.0`

**PlayerInteractElevator**
1. Player's id number
2. Player's displayed nickname
3. Elevator sequence state name `introduced in version 2.0.0`
4. Elevator going up boolean `introduced in version 2.0.0`

**PlayerUnlockGenerator**
1. Player's id number
2. Player's displayed nickname

**PlayerInteractDoor**
1. Player's id number
2. Player's displayed nickname
3. Door name `introduced in version 2.0.0`
4. Can open boolean `introduced in version 2.0.0`

**PlayerInteractGenerator**
1. Player's id number
2. Player's displayed nickname

**PlayerInteractToy** `introduced in version 2.0.0`
1. Player's id number
2. Player's displayed nickname
3. Can search boolean

**PlayerSearchToy** `introduced in version 2.0.0`
1. Player's id number
2. Player's displayed nickname
3. Can search boolean

**PlayerSearchToyAbort** `introduced in version 2.0.0`
1. Player's id number
2. Player's displayed nickname
3. Can search boolean

**PlayerAimWeapon** `introduced in version 2.0.0`
1. Player's id number
2. Player's displayed nickname
3. Item type name
4. Is aiming boolean

**PlayerDryfireWeapon** `introduced in version 2.0.0`
1. Player's id number
2. Player's displayed nickname
3. Item type name

**PlayerReloadWeapon** `introduced in version 2.0.0`
1. Player's id number
2. Player's displayed nickname
3. Item type name

**PlayerShootWeapon** `introduced in version 2.0.0`
1. Player's id number
2. Player's displayed nickname
3. Item type name

**PlayerUnloadWeapon** `introduced in version 2.0.0`
1. Player's id number
2. Player's displayed nickname
3. Item type name

**PlayerToggleWeaponFlashlight** `introduced in version 2.0.0`
1. Player's id number
2. Player's displayed nickname
3. Item type name
4. New flashlight state boolean

**PlayerCancelUsingItem** `introduced in version 2.0.0`
1. Player's id number
2. Player's displayed nickname
3. Item type name

**PlayerChangeItem**
1. Player's id number
2. Player's displayed nickname
3. Old item type name (can be empty) `introduced in version 2.0.0`
4. New item type name (can be empty) `introduced in version 2.0.0`

**PlayerDropAmmo**
1. Player's id number
2. Player's displayed nickname
3. Item type name
4. Amount of dropped ammo

**PlayerDropItem**
1. Player's id number
2. Player's displayed nickname
3. Item type name
4. Is item thrown boolean `introduced in version 2.1.0`

**PlayerPickupItem** `introduced in version 2.0.0`
1. Player's id number
2. Player's displayed nickname
3. Item type name

**PlayerPickupAmmo**
1. Player's id number
2. Player's displayed nickname
3. Item type name
4. Amount of picked ammo `introduced in version 2.0.0`

**PlayerPickupArmor**
1. Player's id number
2. Player's displayed nickname
3. Item type name

**PlayerPickupScp330**
1. Player's id number
2. Player's displayed nickname
3. Item type name

**PlayerSearchPickup**
1. Player's id number
2. Player's displayed nickname
3. Item type name

**PlayerSearchAmmo** `introduced in version 2.0.0`
1. Player's id number
2. Player's displayed nickname
3. Item type name

**PlayerSearchArmor** `introduced in version 2.0.0`
1. Player's id number
2. Player's displayed nickname
3. Item type name

**PlayerThrowItem**
1. Player's id number
2. Player's displayed nickname
3. Item type name

**PlayerToggleFlashlight**
1. Player's id number
2. Player's displayed nickname
3. Is toggled boolean

**PlayerUseItem**
1. Player's id number
2. Player's displayed nickname
3. Item type name

**PlayerInteractScp330**
1. Player's id number
2. Player's displayed nickname

**PlayerThrowProjectile**
1. Player's id number
2. Player's displayed nickname
3. Item type name

**PlayerCoinFlip**
1. Player's id number
2. Player's displayed nickname
3. Is tails boolean

**PlayerReceiveLoadout**
1. Player's id number
2. Player's displayed nickname
3. Inventory reset boolean

**PlayerChangeRadioRange**
1. Player's id number
2. Player's displayed nickname
3. Selected radio range level

**PlayerToggleRadio** `introduced in version 2.0.0`
1. Player's id number
2. Player's displayed nickname
3. New state boolean

**PlayerUseRadio**
1. Player's id number
2. Player's displayed nickname
3. Battery drainage `introduced in version 2.0.0`

> [!IMPORTANT]
> Before version `2.0.0` this event was named `PlayerUsingRadio`.

**LczDecontaminationStart**

**LczDecontaminationAnnouncement**
1. Phase announcement id number

**MapGenerate**
> [!IMPORTANT]
> Before version `2.0.0` this event was named `MapGenerated`.

**ItemSpawn**
1. Item type name

> [!IMPORTANT]
> Before version `2.0.0` this event was named `ItemSpawned`.

**CreatePickup** `introduced in version 2.0.0`
1. Pickup type name

**DestroyPickup** `introduced in version 2.0.0`
1. Pickup type name

**GeneratorActivate**
> [!IMPORTANT]
> Before version `2.0.0` this event was named `GeneratorActivated`.

**PlaceBlood**
1. Player's id number
2. Player's displayed nickname
3. Attacking player's id number `introduced in version 2.1.0`
4. Attacking player's displayed nickname `introduced in version 2.1.0`

**PlaceBulletHole**
1. Player's id number `introduced in version 2.0.0`
2. Player's displayed nickname `introduced in version 2.0.0`
3. Decal type name `introduced in version 2.0.0`

**PlayerEnterHazard** `introduced in version 2.0.0`
1. Player's id number
2. Player's displayed nickname
3. Is hazard active boolean

**PlayerLeaveHazard** `introduced in version 2.0.0`
1. Player's id number
2. Player's displayed nickname
3. Is hazard active boolean

**PlayerIdleTesla** `introduced in version 2.0.0`
1. Player's id number
2. Player's displayed nickname

**PlayerTriggerTesla** `introduced in version 2.0.0`
1. Player's id number
2. Player's displayed nickname

**PlayerUnlockWarhead** `introduced in version 2.0.0`
1. Player's id number
2. Player's displayed nickname

**CassieAnnouncement** `introduced in version 2.0.0`
1. Is custom announcement boolean
2. Make hold boolean
3. Make noise boolean
4. Announcement words

**ExplosionSpawn** `introduced in version 2.0.0`
1. Explosion type name
2. Player's id number (only when explosion is caused by player)
3. Player's displayed nickname (only when explosion is caused by player)

**ProjectileExplode** `introduced in version 2.0.0`
1. Projectile type name
2. Player's id number (only when explosion is caused by player)
3. Player's displayed nickname (only when explosion is caused by player)

**AdminChat** `introduced in version 2.0.0`

**RoundEnd**
1. Leading team name
2. Show summary boolean `introduced in version 2.0.0`

**RoundRestart**

**RoundStart**

**WaitingForPlayers**

**TeamRespawnSelection**
1. Spawned team name

> [!IMPORTANT]
> Before version `2.0.0` this event was named `TeamRespawnSelected`.

**TeamRespawn**
1. Spawned team name
2. Wave size

**WarheadStart**
1. Player's id number
2. Player's displayed nickname

**WarheadStop**
1. Player's id number
2. Player's displayed nickname

**WarheadDetonation**
1. Player's id number `introduced in version 2.0.0`
2. Player's displayed nickname `introduced in version 2.0.0`

**ExecuteCommand** `introduced in version 2.0.0`
1. Command name
2. Command sender's id number (when RA or client console is used)
3. Command sender's displayed nickname (when RA or client console is used)

**CassieQueueScpTermination** `introduced in version 2.0.0`
1. Player's id number
2. Player's displayed nickname
3. Scp role type name
4. Announcement words

**Scp914Activate**
1. Player's id number
2. Player's displayed nickname
3. Selected knob setting

**Scp914KnobChange**
1. Player's id number
2. Player's displayed nickname
3. Selected knob setting

**Scp914InventoryItemUpgrade**
1. Player's id number
2. Player's displayed nickname
3. Item type name
4. Selected knob setting

> [!IMPORTANT]
> Before version `2.0.0` this event was named `Scp914UpgradeInventory`.

**Scp914PickupUpgrade**
1. Item type name
2. Selected knob setting

> [!IMPORTANT]
> Before version `2.0.0` this event was named `Scp914UpgradePickup`.

**Scp914ProcessPlayer**
1. Player's id number
2. Player's displayed nickname
3. Selected knob setting

**Scp106Stalk**
1. Player's id number
2. Player's displayed nickname
3. Is stalk active boolean `introduced in version 2.0.0`

> [!IMPORTANT]
> Before version `2.0.0` this event was named `Scp106Stalking`.

**Scp106Submerge** `introduced in version 2.0.0`
1. Player's id number
2. Player's displayed nickname
3. Is submerging boolean

**Scp106VigorChange** `introduced in version 2.0.0`
1. Player's id number
2. Player's displayed nickname
3. Old vigor value
4. New vigor value

**Scp106TeleportPlayer**
1. Attacker's id number
2. Attacker's displayed nickname
3. Targeted player's id number
4. Targeted player's displayed nickname

**Scp106UseHunterAtlas** `introduced in version 2.0.0`
1. Player's id number
2. Player's displayed nickname

**Scp173PlaySound**
1. Player's id number
2. Player's displayed nickname
3. Sound id name `introduced in version 2.0.0`

**Scp173BreakneckSpeeds**
1. Player's id number
2. Player's displayed nickname
3. Is ability active boolean `introduced in version 2.0.0`

**Scp173NewObserver**
1. Attacker's id number
2. Attacker's displayed nickname
3. Targeted player's id number
4. Targeted player's displayed nickname

**Scp173RemoveObserver** `introduced in version 2.0.0`
1. Attacker's id number
2. Attacker's displayed nickname
3. Targeted player's id number
4. Targeted player's displayed nickname

**Scp173CreateTantrum**
1. Player's id number
2. Player's displayed nickname

**Scp939CreateAmnesticCloud**
1. Player's id number
2. Player's displayed nickname

**Scp939Lunge**
1. Player's id number
2. Player's displayed nickname
3. Lunge state name `introduced in version 2.0.0`

**Scp939Attack**
1. Player's id number
2. Player's displayed nickname
3. Targeted player's id number `introduced in version 2.0.0`
4. Targeted player's displayed nickname `introduced in version 2.0.0`
5. Damage amount `introduced in version 2.0.0`

**Scp079GainExperience**
1. Player's id number
2. Player's displayed nickname
3. Exp amount
4. Exp reason

**Scp079LevelUpTier**
1. Player's id number
2. Player's displayed nickname
3. New tier

**Scp079UseTesla**
1. Player's id number
2. Player's displayed nickname

**Scp079LockdownRoom**
1. Player's id number
2. Player's displayed nickname
3. Room name

**Scp079CancelRoomLockdown**
1. Player's id number
2. Player's displayed nickname
3. Room name

**Scp079LockDoor**
1. Player's id number
2. Player's displayed nickname
3. Door name `introduced in version 2.0.0`

**Scp079UnlockDoor**
1. Player's id number
2. Player's displayed nickname
3. Door name `introduced in version 2.0.0`

**Scp079BlackoutZone**
1. Player's id number
2. Player's displayed nickname
3. Zone name

**Scp079BlackoutRoom**
1. Player's id number
2. Player's displayed nickname
3. Room name

**Scp079ChangeCamera** `introduced in version 2.0.0`
1. Player's id number
2. Player's displayed nickname
3. Camera label

**Scp079Recontainment** `introduced in version 2.0.0`
1. Player's id number
2. Player's displayed nickname
3. Room name

**Scp049ResurrectBody**
1. Player's id number
2. Player's displayed nickname
3. Resurrected player's id number
4. Resurrected player's displayed nickname

**Scp049UseDoctorsCall** `introduced in version 2.0.0`
1. Player's id number
2. Player's displayed nickname

**Scp049UseSense** `introduced in version 2.0.0`
1. Player's id number
2. Player's displayed nickname
3. Resurrected player's id number
4. Resurrected player's displayed nickname

**Scp049_2ConsumeCorpse** `introduced in version 2.0.0`
1. Player's id number
2. Player's displayed nickname
3. Ragdoll role type name

**Scp049_2StartConsumingCorpse** `introduced in version 2.0.0`
1. Player's id number
2. Player's displayed nickname
3. Ragdoll role type name

**Scp096AddTarget**
1. Player's id number
2. Player's displayed nickname
3. Targeted player's id number
4. Targeted player's displayed nickname

> [!IMPORTANT]
> Before version `2.0.0` this event was named `Scp096AddingTarget`.

**Scp096Enrage**
1. Player's id number
2. Player's displayed nickname
3. Initial rage duration `introduced in version 2.0.0`

> [!IMPORTANT]
> Before version `2.0.0` this event was named `Scp096Enraging`.

**Scp096ChangeState**
1. Player's id number
2. Player's displayed nickname
3. New rage state

**Scp096Charge**
1. Player's id number
2. Player's displayed nickname

> [!IMPORTANT]
> Before version `2.0.0` this event was named `Scp096Charging`.

**Scp096PryGate**
1. Player's id number
2. Player's displayed nickname
3. Door name `introduced in version 2.0.0`

> [!IMPORTANT]
> Before version `2.0.0` this event was named `Scp096PryingGate`.

**Scp096TryNotCry**
1. Player's id number
2. Player's displayed nickname

**Scp096StartCrying**
1. Player's id number
2. Player's displayed nickname

**BanIssued**
1. Ban id
2. Ban type

**BanRevoked**
1. Ban id
2. Ban type

**BanUpdated**
1. Ban id
2. Ban type

**RoundEndingConditionsCheck** `introduced in version 2.1.0`
1. Can round end boolean

**Scp079Ping** `introduced in version 2.1.0`
1. Player's id number
2. Player's displayed nickname
3. Ping type

**ObjectiveActivatedGeneratorComplete** `introduced in version 2.2.0`
1. Player's id number
2. Player's displayed nickname
3. Faction name

**ObjectiveComplete** `introduced in version 2.2.0`
1. Player's id number
2. Player's displayed nickname
3. Faction name

**ObjectiveDamagedScpComplete** `introduced in version 2.2.0`
1. Player's id number
2. Player's displayed nickname
3. Targeted player's id number
4. Targeted player's displayed nickname
5. Faction name

**ObjectiveEscapedComplete** `introduced in version 2.2.0`
1. Player's id number
2. Player's displayed nickname
3. Faction name
4. Old role name
5. New role name

**ObjectiveKilledEnemyComplete** `introduced in version 2.2.0`
1. Player's id number
2. Player's displayed nickname
3. Targeted player's id number
4. Targeted player's displayed nickname
5. Faction name

**ObjectivePickedScpItemComplete** `introduced in version 2.2.0`
1. Player's id number
2. Player's displayed nickname
3. Faction name
4. Item type name

**PlayerChangeAttachments** `introduced in version 2.2.0`
1. Player's id number
2. Player's displayed nickname
3. Item type name

**PlayerChangeBadgeVisibility** `introduced in version 2.2.0`
1. Player's id number
2. Player's displayed nickname
3. New visibility boolean

**PlayerDetectedByScp1344** `introduced in version 2.2.0`
1. Player's id number
2. Player's displayed nickname
3. Targeted player's id number
4. Targeted player's displayed nickname

**PlayerInspectKeycard** `introduced in version 2.2.0`
1. Player's id number
2. Player's displayed nickname
3. Item type name

**PlayerInteractWarheadLever** `introduced in version 2.2.0`
1. Player's id number
2. Player's displayed nickname
3. Is warhead enabled boolean

**PlayerJump** `introduced in version 2.2.0`
1. Player's id number
2. Player's displayed nickname

**PlayerMovementStateChange** `introduced in version 2.2.0`
1. Player's id number
2. Player's displayed nickname
3. Old state name
4. New state name

**PlayerProcessJailbirdMessage** `introduced in version 2.2.0`
1. Player's id number
2. Player's displayed nickname
3. Processed message

**PlayerRaPlayerListAddPlayer** `introduced in version 2.2.0`
1. Player's id number
2. Player's displayed nickname
3. Targeted player's id number
4. Targeted player's displayed nickname

**PlayerReceiveAchievement** `introduced in version 2.2.0`
1. Player's id number
2. Player's displayed nickname
3. Achievement id

**PlayerRequestCustomRaInfo** `introduced in version 2.2.0`
1. Player's id number
2. Player's displayed nickname

**PlayerRequestRaPlayerInfo** `introduced in version 2.2.0`
1. Player's id number
2. Player's displayed nickname
3. Targeted player's id number
4. Targeted player's displayed nickname

**PlayerRequestRaPlayerList** `introduced in version 2.2.0`
1. Player's id number
2. Player's displayed nickname

**PlayerRequestRaPlayersInfo** `introduced in version 2.2.0`
1. Player's id number
2. Player's displayed nickname

**PlayerRoomChange** `introduced in version 2.2.0`
1. Player's id number
2. Player's displayed nickname

**PlayerSendAttachmentsPrefs** `introduced in version 2.2.0`
1. Player's id number
2. Player's displayed nickname
3. Item type name

**PlayerSpinRevolver** `introduced in version 2.2.0`
1. Player's id number
2. Player's displayed nickname

**PlayerToggleDisruptorFiringMode** `introduced in version 2.2.0`
1. Player's id number
2. Player's displayed nickname
3. Is single shot enabled boolean

**PlayerZoneChange** `introduced in version 2.2.0`
1. Player's id number
2. Player's displayed nickname
3. Old zone name
4. New zone name

**Scp127GainExperience** `introduced in version 2.2.0`
1. Gained experience

**Scp127LevelUp** `introduced in version 2.2.0`
1. New tier level

**Scp127Talk** `introduced in version 2.2.0`
1. Voiceline name

**Scp3114Dance** `introduced in version 2.2.0`
1. Player's id number
2. Player's displayed nickname
3. Dance id

**Scp3114Disguise** `introduced in version 2.2.0`
1. Player's id number
2. Player's displayed nickname

**Scp3114Reveal** `introduced in version 2.2.0`
1. Player's id number
2. Player's displayed nickname
3. Is forced boolean

**Scp3114StrangleAbort** `introduced in version 2.2.0`
1. Player's id number
2. Player's displayed nickname
3. Targeted player's id number
4. Targeted player's displayed nickname

**Scp3114StrangleStart** `introduced in version 2.2.0`
1. Player's id number
2. Player's displayed nickname
3. Targeted player's id number
4. Targeted player's displayed nickname

**ServerElevatorSequenceChange** `introduced in version 2.2.0`

**Scp173Teleport** `introduced in version 2.3.0`
1. Player's id number
2. Player's displayed nickname
3. Is player allowed to teleport boolean

**BlastDoorChange** `introduced in version 2.4.0`
1. New door state boolean

**RoomLightChange** `introduced in version 2.4.0`
1. Room name
2. New lighst state boolean

**RoomColorChange** `introduced in version 2.4.0`
1. Room name
2. New color hex value

**DoorLockChange** `introduced in version 2.4.0`
1. Door name
2. Lock reason

**CheckpointDoorSequenceChange** `introduced in version 2.4.0`
1. Door name
2. Sequence state

**DoorDamage** `introduced in version 2.4.0`
1. Door name
2. Door damage type
3. Damage value

**DoorRepair** `introduced in version 2.4.0`
1. Door name
2. Door's remaining health

**Scp939Focus** `introduced in version 2.4.0`
1. Player's id number
2. Player's displayed nickname
3. Focus state boolean

**Scp939MimickEnvironment** `introduced in version 2.4.0`
1. Player's id number
2. Player's displayed nickname
3. Played sequence id

**Scp049Attack** `introduced in version 2.4.0`
1. Player's id number
2. Player's displayed nickname
3. Targeted player's id number
4. Targeted player's displayed nickname

**Scp049SenseLooseTarget** `introduced in version 2.4.0`
1. Player's id number
2. Player's displayed nickname
3. Targeted player's id number (only when target player exists)
4. Targeted player's displayed nickname (only when target player exists)

**Scp049SenseKillTarget** `introduced in version 2.4.0`
1. Player's id number
2. Player's displayed nickname
3. Targeted player's id number
4. Targeted player's displayed nickname

**Scp173Snap** `introduced in version 2.4.0`
1. Player's id number
2. Player's displayed nickname
3. Targeted player's id number
4. Targeted player's displayed nickname

**PlayerCheckHitmarker** `introduced in version 2.4.0`
1. Player's id number
2. Player's displayed nickname
3. Targeted player's id number
4. Targeted player's displayed nickname

**PlayerSendHitmarker** `introduced in version 2.4.0`
1. Player's id number
2. Player's displayed nickname
3. Hitmarker size value

**HumeShieldBreak** `introduced in version 2.4.0`
1. Player's id number
2. Player's displayed nickname

**FactionInfluenceChange** `introduced in version 2.4.0`
1. Faction name
2. Influence value

**MilestoneAchievement** `introduced in version 2.4.0`
1. Faction name
2. Milestone index
3. Milestone threshold value

**DeadmanSequenceActivation** `introduced in version 2.4.0`

**ServerShutdown** `introduced in version 2.4.0`

**PlayerInspectItem** `introduced in version 3.0.0`
1. Player's id number
2. Player's displayed nickname
3. Inspected item type id

**Scp1507ProcessMessage** `introduced in version 3.0.0`
1. Player's id number
2. Player's displayed nickname
3. Processed message

**Scp1507Resurrect** `introduced in version 3.0.0`
1. Player's id number
2. Player's displayed nickname
3. Killed player's id number
4. Killed player's displayed nickname
5. Revived player's id number
6. Revived player's displayed nickname
7. Revived player's new role id

**PluginsEnabled** `introduced in version 3.1.0`

# Legacy Events
Here's a complete list of all events which are no longer supported in current versions.

**PlayerCheaterReport** `available before version 2.0.0`
1. Reporter's id number
2. Reporter's displayed nickname
3. Cheater's id number
4. Cheater's displayed nickname
5. Provided reason

**PlayerReport** `available before version 2.0.0`
1. Reporter's id number
2. Reporter's displayed nickname
3. Target player's id number
4. Target player's displayed nickname
5. Provided reason

**PlayerCheckReservedSlot** `available before version 2.0.0`
1. Player's user id.
2. Has reserved slot boolean.

**PlayerDamagedShootingTarget** `available before version 2.0.0`
1. Player's id number
2. Player's displayed nickname
3. Damage amount

**PlayerDamagedWindow** `available before version 2.0.0`
1. Player's id number
2. Player's displayed nickname
3. Damage amount

**PlayerAimWeapon** `available before version 2.0.0`
1. Is aiming boolean
2. Item type name
3. Player's id number
4. Player's displayed nickname

**PlayerDryfireWeapon** `available before version 2.0.0`
1. Item type name
2. Player's id number
3. Player's displayed nickname

**PlayerReloadWeapon** `available before version 2.0.0`
1. Item type name
2. Player's id number
3. Player's displayed nickname

**PlayerShotWeapon** `available before version 2.0.0`
1. Item type name
2. Player's id number
3. Player's displayed nickname

**PlayerUnloadWeapon** `available before version 2.0.0`
1. Item type name
2. Player's id number
3. Player's displayed nickname

**PlayerCancelUsingItem** `available before version 2.0.0`
1. Item type name
2. Player's id number
3. Player's displayed nickname

**PlayerDroppedAmmo** `available before version 2.0.0`
1. Player's id number
2. Player's displayed nickname
3. Item type name
4. Amount of dropped ammo

**PlayerDropedpItem** `available before version 2.0.0`
1. Player's id number
2. Player's displayed nickname
3. Item type name

**PlayerSearchedPickup** `available before version 2.0.0`
1. Player's id number
2. Player's displayed nickname
3. Item type name

**PlayerUsedItem** `available before version 2.0.0`
1. Player's id number
2. Player's displayed nickname
3. Item type name

**PlayerUseHotkey** `available before version 2.0.0`
1. Player's id number
2. Player's displayed nickname
3. Action name

**PlayerPreCoinFlip** `available before version 2.0.0`
1. Player's id number
2. Player's displayed nickname

**PlayerRadioToggle** `available before version 2.0.0`
1. New state boolean
2. Player's id number
3. Player's displayed nickname

**GrenadeExploded** `available before version 2.0.0`
1. Item type name

**RoundEndConditionsCheck** `available before version 2.0.0`

**PlayerGameConsoleCommand** `available before version 2.0.0`
1. Player's id number
2. Player's displayed nickname
3. Executed command

**RemoteAdminCommand** `available before version 2.0.0`
1. Executed commmand

**ConsoleCommand** `available before version 2.0.0`
1. Executed command

**RemoteAdminCommandExecuted** `available before version 2.0.0`
1. Executed command

**PlayerGameConsoleCommandExecuted** `available before version 2.0.0`
1. Player's id number
2. Player's displayed nickname
3. Executed command

**ConsoleCommandExecuted** `available before version 2.0.0`
1. Executed command

**CassieAnnouncesScpTermination** `available before version 2.0.0`
1. Player role name
2. CASSIE announcement

**Scp914PickupUpgraded** `available before version 2.0.0`
1. Item type name
2. Selected knob setting

**Scp914InventoryItemUpgraded** `available before version 2.0.0`
1. Player's id number
2. Player's displayed nickname
3. Item type name
4. Selected knob setting

**Scp173SnapPlayer** `available before version 2.0.0`
1. Attacker's id number
2. Attacker's displayed nickname
3. Targeted player's id number
4. Targeted player's displayed nickname

**Scp049StartResurrectingBody** `available before version 2.0.0`
1. Player's id number
2. Player's displayed nickname
3. Resurrected player's id number
4. Resurrected player's displayed nickname