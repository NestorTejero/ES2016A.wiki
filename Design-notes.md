#Design notes about the Video Game

## Video Game Name
To be defined

## Theme
Game based Tower Defense. In our case, the [tower defense](https://en.wikipedia.org/wiki/Tower_defense) is the building [Colombus Monument](https://en.wikipedia.org/wiki/Columbus_Monument,_Barcelona), at the very end of Ramblas, Barcelona.

#### Attackers
By Order of priority:

1. Dinasours
2. Neanderthals

#### Attackers weapons
1. Stones
2. ...

#### Building
1. Colombus Monument

### Map
Barcelona back in the Prehistoric ages

### How to play
- There are two teams.
- **~~The player can decide what team he wants to play with.~~**
- The aim of the player is to protect himself from the attack of the enemy. This means keeping alive as long as possible.
- The aim of the enemy is to attack and destroy the player.
  - The enemy is programmed with some IA.
  - The enemy has to follow the paths in the map.
- The player protects himself by placing little towers that shoot the enemies.
  - These towers can be created when the player has enough credit.
  - These towers automatically shoot those enemies passing by.
  - **~~These towers can be destroyed by the enemies.~~**
  - These towers are placed with the mouse.
  - These towers are pre-configured: whenever an enemy is close enough, they will shoot. So they work automatically without no need of intervention by the player.
- Once an enemy escapes from all the little towers and gets into the Estàtua de Colom, it hits it. The tower, then, gets lower **and the enemy disappears**. Every time this happens, the tower is closer and closer to the ground. When the tower is in the ground, the player has lost.
- The player protects himself by shooting from the main tower.
- The player gets coins from shooting and killing the enemy.
- These coins can be used to **~~repair towers~~ upgrade towers** and to place new ones.
- Coins are also earned by surviving a **~~"screen" by an amount of time (one minute or so)~~ wave/level**.
- Every time a screen finishes, if the player is still alive he has some time to use the coins to **~~do reparations~~ upgrade towers** and to place little towers.
- While playing in a given screen, the player can also use the coins to **~~do reparations~~ upgrade towers** and to place little towers, but the enemies are attacking in the meanwhile.