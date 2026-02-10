|               |                                                                      |
| ------------- | -------------------------------------------------------------------- |
| `type`        | `HeaderType.ACTOR`                                                   |
| `type_path`   | `/Game/FactoryGame/Character/Player/BP_PlayerState.BP_PlayerState_C` |
| `root_object` | `Persistent_Level`                                                   |

## Components

ShoppingListComponent

## Properties

- `mPlayerHotbars` - список из FGPlayerHotbar
- `mBuildableSubCategoryDefaultMatDesc`
- `mMaterialSubCategoryDefaultMatDesc`
- `mPlayerRules`
  - HasInitialized - BoolProperty
  - NoBuildCost - BoolProperty
  - FlightMode - BoolProperty
  - GodMode - BoolProperty
- `mOwnedPawn` - ObjectReference
- `mHasReceivedInitialItems` - BoolProperty
- `mVisitedAreas` - Список из ObjectReference
- `mShoppingListSettings`
- `mClientIdentityInfo` - ClientIdentityInfo
- `mPlayedMessages` - Список из ObjectReference
- `mRememberedFirstTimeEquipmentClasses` - Список из ObjectReference
- `mNumObservedInventorySlots` - IntProperty
- `mShoppingListComponent` - ObjectReference на ShoppingListComponent
- `mLastSafeCharacterLocation` - Vector

## Trailing

`F106 08000000 9E65E23401001001`

- `F1 06` — служебный префикс / маркер | 06 - возможно variant
- `08 00 00 00` — uint32 LE = 8
- `9E 65 E2 34 01 00 10 01` — mClientIdentityInfo.value.identities[x].payload
