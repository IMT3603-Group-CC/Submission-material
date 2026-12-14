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
| ChaosCarnival.Build.cs |  | Touched | | Some | All  | Touched |
| ShopTransactionComponent.cpp |  | Touched |  | Half | Some | Some |
| ShopTransactionComponent.h |  | Touched |  | Half | Some | Some |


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
| MinigameBase.h |  Touched| Touched | Some | Most | Touched |  |
| MinigameManager.cpp |  Touched|  | Some | Most | Touched |  |
| MinigameManager.h |  Touched|  | Some | Most |  |  |
| MinigameTypes.h |  |  |  | Most | Some |  |

### Minigames/DuckShooting

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| DuckShooter.cpp |  | Touched | All | Touched |  |  |
| DuckShooter.h |  | Touched | All | Touched |  |  |
| DuckShootingMinigame.cpp |  | Touched | All |  |  |  |
| DuckShootingMinigame.h |  | Touched | All |  |  |  |
| DuckTarget.cpp |  |  | All |  |  |  |
| DuckTarget.h |  |  | All |  |  |  |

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
| RockPaperScissorsMinigame.cpp |  |  | Touched | All |  |  |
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
| RollercoasterMinigame.cpp |  All|  | Touched |  |  |  |
| RollercoasterMinigame.h |  All|  |  |  |  |  |
| RollercoasterPlayerComponent.cpp |  All|  |  |  |  |  |
| RollercoasterPlayerComponent.h |  All|  |  |  |  |  |
| RollercoasterScenery.cpp |  All|  |  |  |  |  |
| RollercoasterScenery.h |  All|  |  |  |  |  |
| RollercoasterTrack.cpp |  All|  | Touched |  |  |  |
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
| ShrinkingCarouselMinigame.cpp |  |  | Touched | All |  |  |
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
| ChaosCarnivalPlayerController.cpp |  Touched|  | Some | Touched | Half |  |
| ChaosCarnivalPlayerController.h |  Touched|  | Some | Touched | All |  |
| ChaosCarnivalPlayerControllerSwap.cpp |  |  |  |  | All |  |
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
| ChaosCarnivalPlayerState.cpp |  | Some | Touched | Most | Touched |  |
| ChaosCarnivalPlayerState.h |  | Some/Half | Touched | Some | Touched |  |

### Player/PlayerStatus

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| PlayerStatusComponent.cpp |  | All |  |  |  |  |
| PlayerStatusComponent.h |  | All |  |  |  |  |

### Results

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| EndShowSubsystem.cpp |  |  | Most | Some |  |  |
| EndShowSubsystem.h |  |  | Most | Some |  |  |
| MatchWinnerLibrary.cpp |  |  | Half | Half | Touched |  |
| MatchWinnerLibrary.h |  |  | Half | Half | Touched |  |

### Settings

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| ChaosCarnivalSettings.cpp |  | Some | Touched | Most |  |  |
| ChaosCarnivalSettings.h |  Some| Some | Touched | Half |  |  |

### Shop

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| ChaosShopCatalog.cpp |  |  |  | Most | Most |  |
| ChaosShopCatalog.h |  |  |  | Touched | Most |  |
| ChaosShopTest.cpp |  |  |  | Half | Half |  |
| ChaosShopWidget.cpp |  |  |  | Some | Most |  |
| ChaosShopWidget.h |  |  |  | Some | Most |  |
| ShopCamera.cpp |  |  |  | All |  |  |
| ShopCamera.h |  |  |  | All |  |  |
| ShopTile.cpp |  |  |  | Some | Some | Most |
| ShopTile.h |  |  |  | Some | Some | Most |

### Tiles

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| FallingAnvil.cpp |  |  |  |  | All |  |
| FallingAnvil.h |  |  |  |  | All |  |
| TileManager.cpp |  | Touched |  | Touched | All |  |
| TileManager.h |  |  |  |  | All |  |

### TurnSystem

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| BoardPathTypes.cpp |  Some| Some/Half |  |  | Touched |  |
| BoardPathTypes.h |  Some|  |  |  | Touched |  |
| SlotChoiceTypes.cpp |  Some|  |  | Some | Some |  |
| SlotChoiceTypes.h |  Some|  |  | Some |  |  |
| TurnManager.cpp |  Touched|  | Half | Some | Touched |  |
| TurnManager.h |  Touched|  | Half | Some | Touched |  |
| TurnManagerBoardMovement.cpp |  | Most | Touched | Touched | Some |  |
| TurnManagerItemEffects.cpp |  |  |  | Most | Touched |  |
| TurnManagerItems.cpp |  |  | Some | Half |  |  |
| TurnManagerPlayers.cpp |  Some|  | Some | Some |  |  |
| TurnManagerSlot.cpp |  | Half/Some | Some | Some |  |  |
| TurnManagerTiles.cpp |  |  | Some | Touched | Some |  |

### TurnSystem/Testing

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| AnvilTileTest.cpp |  |  |  |  |  |  |
| BoardMonsterTest.cpp |  |  |  |  | All |  |
| BoardPathDirectionTest.cpp |  |  |  |  |  |  |
| BoardPlayerCountTest.cpp |  |  |  |  | All |  |
| BoardPortalTest.cpp |  |  |  |  | All |  |
| BoardTileMovementTest.cpp |  |  |  |  | All |  |
| ItemActionTest.cpp |  |  |  | All |  |  |
| ItemTestBoard.h |  |  |  | All |  |  |
| ItemUseTest.cpp |  |  |  | All |  |  |
| JokerTileTest.cpp |  |  |  |  | Touched |  |
| MinigameCountdownTest.cpp |  |  |  |  |  |  |
| MinigameCurtainTest.cpp |  |  |  | All |  |  |
| MinigameReadyPanelPIETest.cpp |  |  |  |  | All |  |
| MinigameTileTest.cpp |  All|  |  |  | Touched |  |
| MinigameWatchersTest.cpp |  |  |  |  |  |  |
| PlayerCharacterTest.cpp |  |  |  | All |  |  |
| PlayerLeaveTest.cpp |  All|  |  |  |  |  |
| SabotageFeedbackTest.cpp |  |  |  | Most | Some |  |
| ShopDistanceTest.cpp |  All|  |  |  |  |  |
| ShopTileTest.cpp |  |  |  | Half |  |  |
| SlotValueChoiceTest.cpp |  Some|  |  |  | Touched |  |
| SuspensionTileTest.cpp |  |  |  |  | All |  |
| SwapTileTest.cpp |  |  |  |  |  | All |
| TrapEffectsTest.cpp |  |  |  | All |  |  |
| TurnSystemKeyTester.cpp |  |  | Most | Touched |  |  |
| TurnSystemKeyTester.h |  |  | Most | Touched |  |  |
| UtilityEffectsTest.cpp |  |  |  | All |  |  |
| WeaponEffectsTest.cpp |  |  |  | All |  |  |

### UI

| File | Frikk | Arpit | Bjørn Ivar | Simen | Mahmoud | Eyob |
|---|---|---|---|---|---|---|
| CarnivalHudTypes.cpp |  | All |  |  |  |  |
| CarnivalHudTypes.h |  | All |  |  |  |  |
| CarnivalHudWidget.cpp |  Touched| All |  |  |  |  |
| CarnivalHudWidget.h |  | All |  |  |  |  |
| CarnivalPalette.h |  |  | Some |  |  |  |
| ChaosCarnivalHUD.cpp |  Touched|  | Touched | Some | Touched |  |
| ChaosCarnivalHUD.h |  Touched|  | Touched | Some | Touched |  |
| ItemIcon.cpp |  |  |  | All |  |  |
| ItemIcon.h |  |  |  | All |  |  |
| PlayerCardWidget.cpp |  | All |  |  |  |  |
| PlayerCardWidget.h |  | All |  |  |  |  |
| ResultWidget.cpp |  |  |  |  | All |  |
| ResultWidget.h |  |  |  |  | All |  |
| SwapPlayerWidget.cpp |  |  |  |  | All |  |
| SwapPlayerWidget.h |  |  |  |  | All |  |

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
| SlotChoicePanelWidget.cpp |  Touched| Most |  |  | Touched |  |
| SlotChoicePanelWidget.h |  Touched|  |  |  | Touched |  |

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
| SabotageFeedWidget.cpp |  |  |  | Most | Touched |  |
| SabotageFeedWidget.h |  |  |  | Most | Touched |  |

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
