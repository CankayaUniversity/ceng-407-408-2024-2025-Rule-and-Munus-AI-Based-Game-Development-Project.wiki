#  Test Results
## Individual Test Results
Tables of Individual Test Results


| TC ID    | Date Run | Priority | Run By |  Result | Explanation
|----------|--------------|----------|-----------|-----------|-----------|
| WP.GC.01 | 15.05.2025       | H        | Ömer Yurtalan | Pass | The player is going to the Colosseum.|
| WP.GC.01 | 15.05.2025       | H        | Ömer Yurtalan | Fail | The login is not controlled using tier data.|

| TC ID    | Date Run | Priority | Run By |  Result | Explanation
|----------|--------------|----------|-----------|-----------|-----------|
| WP.SC.01 | 15.05.2025       | H        | Ömer Yurtalan | Pass | The player can attack, defend, and move.|
| WP.SC.02 | 15.05.2025       | H        | Ömer Yurtalan | Pass| When the battle starts, data like health and stamina are correct.|

| TC ID    | Date Run | Priority | Run By |  Result | Explanation
|----------|--------------|----------|-----------|-----------|-----------|
| WP.ACW.01 | 15.05.2025       | H        | Ömer Yurtalan | Pass | The calculation is correct.|
| WP.ACW.02 | 15.05.2025       | H        | Ömer Yurtalan | Pass| Damage decreases according to the armor’s strength.|

| TC ID    | Date Run | Priority | Run By |  Result | Explanation
|----------|--------------|----------|-----------|-----------|-----------|
| WP.ACS.01 | 15.05.2025       | M        | Ömer Yurtalan | Fail | Spell is not available yet.|
| WP.ACS.02 | 15.05.2025       | M        | Ömer Yurtalan | Fail | Spell is not available yet.|
| WP.ACS.03 | 15.05.2025       | M       | Ömer Yurtalan | Fail | Spell is not available yet.|


| TC ID    | Date Run | Priority | Run By |  Result | Explanation
|----------|--------------|----------|-----------|-----------|-----------|
| WP.M.01 | 15.05.2025       | H        | Ömer Yurtalan | Pass | Movements are working.|
| WP.M.02 | 15.05.2025       | H       | Ömer Yurtalan | Pass | Cannot go outside a certain area.|

| TC ID    | Date Run | Priority | Run By |  Result | Explanation
|----------|--------------|----------|-----------|-----------|-----------|
| WP.D.01 | 15.05.2025       | H        | Ömer Yurtalan | Pass | Player blocks attacks and reduces damage, gets stuck by movement limits.|
| WP.D.02 | 15.05.2025       | H       | Ömer Yurtalan | Pass | There is no mistake in damage calculation.|

| TC ID    | Date Run | Priority | Run By |  Result | Explanation
|----------|--------------|----------|-----------|-----------|-----------|
| WP.ET.01 | 15.05.2025       | H        | Ömer Yurtalan | Pass | Can move from peace phase to war phase.|
| WP.ET.02 | 15.05.2025       | H       | Ömer Yurtalan | Pass | Cannot move to gather phase.|


| TC ID    | Date Run | Priority | Run By |  Result | Explanation
|----------|--------------|----------|-----------|-----------|-----------|
| WP.FP.01 | 15.05.2025       | H        | Ömer Yurtalan | Fail |Return to village after war is not ready yet|
| WP.FP.02 | 15.05.2025       | H       | Ömer Yurtalan | Fail | Return to village after war is not ready yet|







| TC ID    | Date Run | Priority | Run By |  Result | Explanation
|----------|--------------|----------|-----------|-----------|-----------|
| AB.AC.01 | 15.05.2025       | H        | Ömer Yurtalan | Pass | The AI has the features that the player has.|

| TC ID    | Date Run | Priority | Run By |  Result | Explanation
|----------|--------------|----------|-----------|-----------|-----------|
| AB.MRD.CP.01| 15.05.2025     | M        | Ömer Yurtalan  | Fail | The AI does not use the player’s past data to find a result in the war phase.|

| TC ID    | Date Run | Priority | Run By |  Result | Explanation
|----------|--------------|----------|-----------|-----------|-----------|
| AB.MRD.AP.01| 15.05.2025    | H        |  Ömer Yurtalan  | Pass | AI makes correct decisions based on player and opponent stats.|
| AB.MRD.AP.02| 15.05.2025        | H       |  Ömer Yurtalan  | Pass  |     AI makes wrong decisions due to poor evaluation of player’s equipment. |

| TC ID    | Date Run | Priority | Run By |  Result | Explanation
|----------|--------------|----------|-----------|-----------|-----------|
| AB.MRD.AP.01| 15.05.2025    | L        |  Ömer Yurtalan  | Pass | AI prioritizes protecting weak parts.|


| TC ID    | Date Run | Priority | Run By |  Result | Explanation
|----------|--------------|----------|-----------|-----------|-----------|
| AB.MM.01 | 15.05.2025    | M        |  Ömer Yurtalan  | Pass | AI makes a mistake. |
| AB.MM.02 | 15.05.2025    | M        |  Ömer Yurtalan  | Pass | Even using player’s data, AI can make wrong choices.|

| TC ID      | Date Run    | Priority | Run By      | Result      | Explanation                                                   |
|------------|-------------|----------|-------------|-------------|---------------------------------------------------------------|
| PP.TM.01   | –           | H        | Semih Oğuz  | Fail	  | Building system is not yet implemented.                      |
| PP.TM.02   | 15.05.2025  | M        | Semih Oğuz  | Pass        | Building upgrade correctly consumes materials and increases level. |

| TC ID      | Date Run    | Priority | Run By      | Result      | Explanation                                                   |
|------------|-------------|----------|-------------|-------------|---------------------------------------------------------------|
| PP.STP.01  | –           | H        | Semih Oğuz  | Fail	  | Stat point assignment and attribute reflection not implemented. |

| TC ID      | Date Run    | Priority | Run By      | Result      | Explanation                                                   |
|------------|-------------|----------|-------------|-------------|---------------------------------------------------------------|
| PP.NPC.01  | –           | M        | Semih Oğuz  | Fail	  | NPC system and interaction not implemented yet.               |


| TC ID      | Date Run    | Priority | Run By      | Result      | Explanation                                                   |
|------------|-------------|----------|-------------|-------------|---------------------------------------------------------------|
| PP.INV.01  | 15.05.2025  | H        | Semih Oğuz  | Pass        | Inventory UI opens correctly and icons are shown dynamically. |
| PP.INV.02  | –           | M        | Semih Oğuz  | Fail  	  | Item dropping logic not implemented.                          |
| PP.INV.03  | –           | M        | Semih Oğuz  | Fail  	  | Equip/unequip logic is not yet available.                     |

| TC ID      | Date Run    | Priority | Run By      | Result      | Explanation                                                   |
|------------|-------------|----------|-------------|-------------|---------------------------------------------------------------|
| PP.TUT.01  | –           | H        | Semih Oğuz  | Fail  	  | Tutorial panel not triggered on game start.                   |
| PP.TUT.02  | –           | L        | Semih Oğuz  | Fail  	  | Skip tutorial logic not implemented.                          |
| PP.TUT.03  | –           | L        | Semih Oğuz  | Fail  	  | Tutorial completion and transition logic is missing.          |
