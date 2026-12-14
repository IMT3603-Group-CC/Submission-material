# Touched Matrix – Chaos Carnival

## Claim rules

| | # claim |Others| All	| Most | Half | Some | Touched |
|----|----|-|----|----|----|----|----|
| All	| 1 || 0 | 0 | 0 | 0 | N |
| Most | 1 || 0 | 0 | 0 | N | N |
| Half | 2 || 0 | 0 | 1 | N | N |
| Some | N || 0 | 1 | 1 | N | N |
| Touched | N || 1 | 1 | 2 | N | N |

**Legend:** All · Most · Half · Some · Touched (leave the cell empty if you did not work on the file)

## Code

Paths are relative to `Source/ChaosCarnival/` unless stated otherwise.

### (root)

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| ChaosCarnival.Build.cs |  | Touched | | Some |  | Touched |
| ShopTransactionComponent.cpp |  | Touched |  | Half |  | Some |
| ShopTransactionComponent.h |  | Touched |  | Half |  | Some |


### Audio

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| BoardMusicComponent.cpp |  Most|  |  | Some |  |  |
| BoardMusicComponent.h |  Most|  |  | Some |  |  |
| MenuMusicSubsystem.cpp |  All|  |  |  |  |  |
| MenuMusicSubsystem.h |  All|  |  |  |  |  |
| MusicSettingsLibrary.cpp |  All|  |  |  |  |  |
| MusicSettingsLibrary.h |  All|  |  |  |  |  |
| GameSounds.cpp |  |  |  | All |  | Touched |
| GameSounds.h |  |  |  | All |  | Touched |

### Core

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| ChaosCarnivalGameModeBase.cpp |  Half| Some |  | Touched |  | Touched |
| ChaosCarnivalGameModeBase.h |  Half| Some |  | Touched |  | Touched |
| ChaosCarnivalGameState.cpp |  Some| Half/Most |  |  |  | Touched |
| ChaosCarnivalGameState.h |  Some| Half/Most |  |  |  | Touched |

### Debug

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| JokerCardTestPickup.cpp |  | All |  |  |  |  |
| JokerCardTestPickup.h |  | All |  |  |  |  |
| TestMinigame.cpp |  |  |  | All |  |  |
| TestMinigame.h |  |  |  | All |  |  |

### Inventory

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| InventoryComponent.cpp |  |  |  | All |  | Touched |
| InventoryComponent.h |  |  |  | All |  | Touched |

### Items

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| ItemDefinition.cpp |  |  |  | All |  | Touched |
| ItemDefinition.h |  |  |  | All |  | Touched |
| ItemUseComponent.cpp |  |  |  | All |  | Touched |
| ItemUseComponent.h |  |  |  | All |  | Touched |
| TrapItemDefinition.cpp |  |  |  | All |  |  |
| TrapItemDefinition.h |  |  |  | All |  |  |
| UtilityItemDefinition.cpp |  |  |  | All |  |  |
| UtilityItemDefinition.h |  |  |  | All |  |  |
| WeaponItemDefinition.cpp |  |  |  | All |  |  |
| WeaponItemDefinition.h |  |  |  | All |  |  |
| ItemActionComponent.cpp |  |  |  | All |  | Touched |
| ItemActionComponent.h |  |  |  | All |  | Touched |
| TrapMarker.cpp |  |  |  | All |  |  |
| TrapMarker.h |  |  |  | All |  |  |

### Microphone

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| MicLoudnessComponent.cpp |  All|  |  |  |  |  |
| MicLoudnessComponent.h |  All|  |  |  |  |  |

### Minigames

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| MinigameBase.cpp |  Touched| Some |  | Most |  |  |
| MinigameBase.h |  Touched| Some |  | Most |  |  |
| MinigameManager.cpp |  Touched|  |  | Most |  |  |
| MinigameManager.h |  Touched|  |  | Most |  |  |
| MinigameTypes.h |  |  |  | Most |  |  |

### Minigames/DuckShooting

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| DuckShooter.cpp |  | Touched |  | Touched |  |  |
| DuckShooter.h |  | Touched |  | Touched |  |  |
| DuckShootingMinigame.cpp |  | Touched |  |  |  |  |
| DuckShootingMinigame.h |  | Touched |  |  |  |  |
| DuckTarget.cpp |  |  |  |  |  |  |
| DuckTarget.h |  |  |  |  |  |  |

### Minigames/HighStriker

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| HighStrikerMinigame.cpp |  | All |  | Touched |  |  |
| HighStrikerMinigame.h |  | All |  |  |  |  |
| HighStrikerPawn.cpp |  | All |  | Touched |  |  |
| HighStrikerPawn.h |  | All |  | Touched |  |  |

### Minigames/RockPaperScissors

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| RockPaperScissorsMinigame.cpp |  |  |  | All |  |  |
| RockPaperScissorsMinigame.h |  |  |  | All |  |  |
| RockPaperScissorsPlayerComponent.cpp |  |  |  | All |  |  |
| RockPaperScissorsPlayerComponent.h |  |  |  | All |  |  |
| RockPaperScissorsWidget.cpp |  |  |  | All |  |  |
| RockPaperScissorsWidget.h |  |  |  | All |  |  |

### Minigames/Rollercoaster

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| RollercoasterCart.cpp |  All|  |  | Touched |  |  |
| RollercoasterCart.h |  All|  |  | Touched |  |  |
| RollercoasterMinigame.cpp |  All|  |  |  |  |  |
| RollercoasterMinigame.h |  All|  |  |  |  |  |
| RollercoasterPlayerComponent.cpp |  All|  |  |  |  |  |
| RollercoasterPlayerComponent.h |  All|  |  |  |  |  |
| RollercoasterScenery.cpp |  All|  |  |  |  |  |
| RollercoasterScenery.h |  All|  |  |  |  |  |
| RollercoasterTrack.cpp |  All|  |  |  |  |  |
| RollercoasterTrack.h |  All|  |  |  |  |  |
| RollercoasterWidget.cpp |  All|  |  |  |  |  |
| RollercoasterWidget.h |  All|  |  |  |  |  |

### Minigames/SafeCracking

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| CrackableSafe.cpp |  |  |  |  | All |  |
| CrackableSafe.h |  |  |  |  | All |  |
| SafeCrackingPawn.cpp |  |  |  |  | All |  |
| SafeCrackingPawn.h |  |  |  |  | All |  |
| SafeCrackingWidget.cpp |  |  |  |  | All |  |
| SafeCrackingWidget.h |  |  |  |  | All |  |
| SafeRaceGameMode.cpp |  |  |  | Touched | All |  |
| SafeRaceGameMode.h |  |  |  |  | All |  |
| SafeRaceManager.cpp |  |  |  | Touched | All |  |
| SafeRaceManager.h |  |  |  | Touched | All |  |
| SafeRacePIETest.cpp |  |  |  |  | All |  |
| SafeRaceTest.cpp |  |  |  |  | All |  |
| SafeRaceTypes.h |  |  |  |  | All |  |
| SafeSecret.cpp |  |  |  |  | All |  |
| SafeSecret.h |  |  |  |  | All |  |

### Minigames/ShrinkingCarousel

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| CarnivalTent.cpp |  |  |  | All |  |  |
| CarnivalTent.h |  |  |  | All |  |  |
| CarouselCharacter.cpp |  |  |  | All |  |  |
| CarouselCharacter.h |  |  |  | All |  |  |
| CarouselHudWidget.cpp |  |  |  | All |  |  |
| CarouselHudWidget.h |  |  |  | All |  |  |
| CarouselPlatform.cpp |  |  |  | All |  |  |
| CarouselPlatform.h |  |  |  | All |  |  |
| ShrinkingCarouselMinigame.cpp |  |  |  | All |  |  |
| ShrinkingCarouselMinigame.h |  |  |  | All |  |  |

### Monsters

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| BoardMonster.cpp |  |  |  |  | All |  |
| BoardMonster.h |  |  |  |  | All |  |
| BoardMonsterManager.cpp |  |  |  |  | All |  |
| BoardMonsterManager.h |  |  |  |  | All |  |
| Gallowgrin.cpp |  |  |  |  | All |  |
| Knellmare.cpp |  |  |  |  | All |  |
| MonsterSpawnCamera.cpp |  |  |  |  | All |  |
| MonsterSpawnCamera.h |  |  |  |  | All |  |
| Thornmantle.cpp |  |  |  |  | All |  |


### Movement

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| BoardPawnMovementComponent.cpp |  |  |  | Some | All |  |
| BoardPawnMovementComponent.h |  |  |  | Some | All |  |
| BoardPortalAnimation.cpp |  | Touched |  |  | All |  |

### Movement/SlotMachine

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| SlotSymbolTypes.cpp |  Most|  |  |  |  |  |
| SlotSymbolTypes.h |  Most|  |  |  |  |  |
| slotMachineMechanic.cpp |  Most|  |  | Touched |  |  |
| slotMachineMechanic.h |  Most| Touched |  | Touched |  |  |

### Multiplayer

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| LanSessionSubsystem.cpp |  |  |  | All |  |  |
| LanSessionSubsystem.h |  |  |  | All |  |  |
| LobbyCharacterTest.cpp |  |  |  | All |  |  |
| LobbyGameMode.cpp |  Some|  |  | Most |  |  |
| LobbyGameMode.h |  Some|  |  | Most |  |  |
| LobbyGameState.cpp |  All|  |  |  |  |  |
| LobbyGameState.h |  All|  |  |  |  |  |
| LobbyPlayerController.cpp |  |  |  | All |  |  |
| LobbyPlayerController.h |  |  |  | All |  |  |
| LobbyPlayerState.cpp |  |  |  | All |  |  |
| LobbyPlayerState.h |  |  |  | All |  |  |
| LobbyRoundsTest.cpp |  All|  |  |  |  |  |
| LobbySlab.cpp |  |  |  | All |  |  |
| LobbySlab.h |  |  |  | All |  |  |
| OnlineSessionSubsystem.cpp |  |  |  | All |  |  |
| OnlineSessionSubsystem.h |  |  |  | All |  |  |
| RelayHostTunnel.cpp |  |  |  | All |  |  |
| RelayHostTunnel.h |  |  |  | All |  |  |

### Multiplayer/UI

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| LanGameRowWidget.cpp |  |  |  | All |  |  |
| LanGameRowWidget.h |  |  |  | All |  |  |
| LanMenuWidget.cpp |  |  |  | All |  |  |
| LanMenuWidget.h |  |  |  | All |  |  |
| LobbySlabWidget.cpp |  |  |  | All |  |  |
| LobbySlabWidget.h |  |  |  | All |  |  |
| LobbyWidget.cpp |  Some|  |  | Most |  |  |
| LobbyWidget.h |  Some|  |  | Most |  |  |
| MultiplayerButtonWidget.cpp |  |  |  | All |  |  |
| MultiplayerButtonWidget.h |  |  |  | All |  |  |

### Player

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| ChaosCarnivalPlayerController.cpp |  Touched|  |  | Touched | All |  |
| ChaosCarnivalPlayerController.h |  Touched|  |  | Touched | All |  |
| ChaosCarnivalPlayerControllerSwap.cpp |  |  |  |  |  |  |
| PlayerCharacterAnimComponent.cpp |  |  |  | All |  |  |
| PlayerCharacterAnimComponent.h |  |  |  | All |  |  |

### Player/Health

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| DamageInfo.h |  | All |  |  |  |  |
| HealthComponent.cpp |  | All |  |  |  |  |
| HealthComponent.h |  | All |  |  |  |  |

### Player/PlayerResources

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| JokerCardComponent.cpp |  | All |  |  |  |  |
| JokerCardComponent.h |  | All |  |  |  |  |
| TicketComponent.cpp |  | All |  |  |  |  |
| TicketComponent.h |  | All |  |  |  |  |

### Player/PlayerState

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| ChaosCarnivalPlayerState.cpp |  | Some |  | Most |  |  |
| ChaosCarnivalPlayerState.h |  | Some/Half |  | Some |  |  |

### Player/PlayerStatus

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| PlayerStatusComponent.cpp |  | All |  |  |  |  |
| PlayerStatusComponent.h |  | All |  |  |  |  |

### Results

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| EndShowSubsystem.cpp |  |  |  | Some |  |  |
| EndShowSubsystem.h |  |  |  | Some |  |  |
| MatchWinnerLibrary.cpp |  |  |  | Half |  |  |
| MatchWinnerLibrary.h |  |  |  | Half |  |  |

### Settings

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| ChaosCarnivalSettings.cpp |  | Some |  | Most |  |  |
| ChaosCarnivalSettings.h |  Some| Some |  | Half |  |  |

### Shop

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| ChaosShopCatalog.cpp |  |  |  | Most | Most |  |
| ChaosShopCatalog.h |  |  |  | Touched | Most |  |
| ChaosShopTest.cpp |  |  |  | Half |  |  |
| ChaosShopWidget.cpp |  |  |  | Some | Most |  |
| ChaosShopWidget.h |  |  |  | Some | Most |  |
| ShopCamera.cpp |  |  |  | All |  |  |
| ShopCamera.h |  |  |  | All |  |  |
| ShopTile.cpp |  |  |  | Some | Touched | Most |
| ShopTile.h |  |  |  | Some | Touched | Most |

### Tiles

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| FallingAnvil.cpp |  |  |  |  |  |  |
| FallingAnvil.h |  |  |  |  |  |  |
| TileManager.cpp |  | Touched |  | Touched | All |  |
| TileManager.h |  |  |  |  | All |  |

### TurnSystem

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| BoardPathTypes.cpp |  Some| Some/Half |  |  |  |  |
| BoardPathTypes.h |  Some|  |  |  |  |  |
| SlotChoiceTypes.cpp |  Some|  |  | Some |  |  |
| SlotChoiceTypes.h |  Some|  |  | Some |  |  |
| TurnManager.cpp |  Touched|  |  | Some |  |  |
| TurnManager.h |  Touched|  |  | Some |  |  |
| TurnManagerBoardMovement.cpp |  |  |  | Touched |  |  |
| TurnManagerItemEffects.cpp |  |  |  | Most |  |  |
| TurnManagerItems.cpp |  |  |  | Half |  |  |
| TurnManagerPlayers.cpp |  Some|  |  | Some |  |  |
| TurnManagerSlot.cpp |  | Half/Some |  | Some |  |  |
| TurnManagerTiles.cpp |  |  | All | Touched | Some |  |

### TurnSystem/Testing

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| AnvilTileTest.cpp |  |  |  |  |  |  |
| BoardMonsterTest.cpp |  |  |  |  |  |  |
| BoardPathDirectionTest.cpp |  |  |  |  |  |  |
| BoardPlayerCountTest.cpp |  |  |  |  |  |  |
| BoardPortalTest.cpp |  |  |  |  | All |  |
| BoardTileMovementTest.cpp |  |  |  |  | All |  |
| ItemActionTest.cpp |  |  |  | All |  |  |
| ItemTestBoard.h |  |  |  | All |  |  |
| ItemUseTest.cpp |  |  |  | All |  |  |
| JokerTileTest.cpp |  |  |  |  |  |  |
| MinigameCountdownTest.cpp |  |  |  |  |  |  |
| MinigameCurtainTest.cpp |  |  |  | All |  |  |
| MinigameReadyPanelPIETest.cpp |  |  |  |  |  |  |
| MinigameTileTest.cpp |  All|  |  |  |  |  |
| MinigameWatchersTest.cpp |  |  |  |  |  |  |
| PlayerCharacterTest.cpp |  |  |  | All |  |  |
| PlayerLeaveTest.cpp |  All|  |  |  |  |  |
| SabotageFeedbackTest.cpp |  |  |  | Most |  |  |
| ShopDistanceTest.cpp |  All|  |  |  |  |  |
| ShopTileTest.cpp |  |  |  | Half |  |  |
| SlotValueChoiceTest.cpp |  Some|  |  |  |  |  |
| SuspensionTileTest.cpp |  |  |  |  |  |  |
| SwapTileTest.cpp |  |  |  |  |  |  |
| TrapEffectsTest.cpp |  |  |  | All |  |  |
| TurnSystemKeyTester.cpp |  |  |  | Touched |  |  |
| TurnSystemKeyTester.h |  |  |  | Touched |  |  |
| UtilityEffectsTest.cpp |  |  |  | All |  |  |
| WeaponEffectsTest.cpp |  |  |  | All |  |  |

### UI

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| CarnivalHudTypes.cpp |  | All |  |  |  |  |
| CarnivalHudTypes.h |  | All |  |  |  |  |
| CarnivalHudWidget.cpp |  Touched| All |  |  |  |  |
| CarnivalHudWidget.h |  | All |  |  |  |  |
| CarnivalPalette.h |  |  |  |  |  |  |
| ChaosCarnivalHUD.cpp |  Touched|  |  | Some |  |  |
| ChaosCarnivalHUD.h |  Touched|  |  | Some |  |  |
| ItemIcon.cpp |  |  |  | All |  |  |
| ItemIcon.h |  |  |  | All |  |  |
| PlayerCardWidget.cpp |  | All |  |  |  |  |
| PlayerCardWidget.h |  | All |  |  |  |  |
| ResultWidget.cpp |  |  |  |  | All |  |
| ResultWidget.h |  |  |  |  | All |  |

### UI/ItemUse

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| ItemUseWidget.cpp |  |  |  | All |  |  |
| ItemUseWidget.h |  |  |  | All |  |  |

### UI/MainMenu

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| MainMenuFlyover.cpp |  Most|  |  | Some |  |  |
| MainMenuFlyover.h |  Most|  |  | Some |  |  |
| MainMenuFlyoverTest.cpp |  All|  |  |  |  |  |
| MainMenuFlyoverTypes.cpp |  All |  |  |  |  |  |
| MainMenuFlyoverTypes.h |  All|  |  |  |  |  |
| MainMenuLayoutTest.cpp |  All|  |  |  |  |  |

### UI/Panels

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| HudPanelWidget.cpp |  Touched| All |  |  |  |  |
| HudPanelWidget.h |  Touched| All |  |  |  |  |

### UI/Panels/Action

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| ActionPanelWidget.cpp |  Touched| Most |  | Some |  |  |
| ActionPanelWidget.h |  Touched| Most |  | Touched |  |  |
| SlotChoiceButtonWidget.cpp |  | Most |  | Touched |  |  |
| SlotChoiceButtonWidget.h |  | All |  |  |  |  |
| SlotChoicePanelWidget.cpp |  Touched| Most |  |  |  |  |
| SlotChoicePanelWidget.h |  Touched|  |  |  |  |  |

### UI/Panels/PathDecision

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| PathDecisionPanelWidget.cpp |  | All |  |  |  |  |
| PathDecisionPanelWidget.h |  | All |  |  |  |  |
| PathOptionButtonWidget.cpp |  | All |  |  |  |  |
| PathOptionButtonWidget.h |  | All |  |  |  |  |

### UI/Panels/PauseMenu

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| PauseMenuWidget.cpp |  All|  |  |  |  |  |
| PauseMenuWidget.h |  All|  |  |  |  |  |

### UI/SabotageFeed

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| SabotageFeedWidget.cpp |  |  |  | Most |  |  |
| SabotageFeedWidget.h |  |  |  | Most |  |  |

### UI/TentCurtain

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| TentCurtainComponent.cpp |  |  |  | All |  |  |
| TentCurtainComponent.h |  |  |  | All |  |  |
| TentCurtainWidget.cpp |  |  |  | All |  |  |
| TentCurtainWidget.h |  |  |  | All |  |  |

### .github/workflows

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| ci.yml |  |  |  |  | All |  |

### scripts/audio

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| generate_rollercoaster_sounds.py |  All|  |  |  |  |  |

### scripts/ci

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| check_repository.py |  |  |  |  | All |  |

### scripts/package

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| package-linux-from-windows.bat |  All|  |  |  |  |  |
| package-linux.sh |  All|  |  |  |  |  |
| package-mac.sh |  All|  |  |  |  |  |
| package-windows.bat |  All|  |  |  |  |  |
