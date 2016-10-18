# Què volem per l'Sprint 1? Idees

- Un menú per poder elegir característiques de la partida.
- Començar a jugar.
- Un terreny amb textura bàsica (pot ser pla).
- Modelatge amb estètica bàsica de la torre.
- Que la torre llenci algun tipus de projectil.
- Modelatge amb estètica bàsica d'almenys un enemic.
- Que els enemics llencin algun tipus de projectil.
- Música i efectes sonors: Posar música de fons als títols principals i fer l'efecte de so al llançar algun projectil.
- Llum i ambientació: Col·locar una llum que faci un ambient UB (a definir què vol dir això).
- Càmera: Es vol veure una càmera isomètrica que enfoqui la torre contínuament.


# Com ho volem fer?

A classe vam recórrer el [Product backlog](Product backlog). Posteriorment, a les [Design notes](Design notes) hem perfilat l'abast del joc d'una forma més precisa.

A l'hora d'afrontar aquest sprint hauríeu de fer el següent:

- A cada equip, agafeu el backlog amb les èpiques que vam identificar com pròpies del vostre equip.
- Creeu tasques/issues que les referenciïn d'acord al comentat a classe.

Per exemple, donat _#1 As a player I want to place units in order to beat the enemy units. TEAMS A, B, C_, 
- el team A (models i buildings) pot crear una història del tipus _#1.1 As a player I want to have units._, per la qual crearíeu diferents tasques del tipus _1/ Crear torreta que llenci pedres_ i _2/ Visualitzar ombra de la torreta al terra_ o similar.
- En paral·lel, l'equip B (lògica) podria crear _1/ Implementar acció de llençar pedres_, _2/ Implementar acció d'indicar quant crèdit de pedres li queda a la torreta_.

Valoreu quantes hores pot significar una tasca determinada i poseu tantes tasques fins que sumin 8 h totals per persona i sprint.

Pot ajudar-vos editar la pàgina de _Product backlog_ creant una subsecció per cada equip on anar desglossant les èpiques en històries.

# TEAM A
Scrum master: Arenas Ferriz Carlos

## Epics
* \#1 Crear torretes
* \#2 Crear personatges
* \#3 Crear montura
* \#4 Pintar la textura de les torretes
* \#5 Pintar la textura dels personatges
* \#6 Pintar la textura de la montura

## Sprint 1 Task Backlog
- [#15](../issues/15) Crear diseño del modelo de Torreta *8 hours*
- [#16](../issues/16) Crear diseño del modelo de Torreta *8 hours*
- [#17](../issues/17) Crear diseño de personaje Cavernicola *8 hours*
- [#18](../issues/18) Crear diseño de torreta final *8 hours*
- [#19](../issues/19) Crear diseño de personaje cavernicola básico *8 hours*
- [#20](../issues/20) Crear diseño de montura *8 hours*

 

# TEAM B
Scrum master: Mier Pons Aitor

## Epics
* \#1 As a player I want to place entities in order to beat the enemy entities. TEAMS A, B
* \#2 As a player I want some important entity to defend as a main objective.
* \#3 As a Game Designer I want to have different resources to create new entities.
* \#4 As a Game Designer I want several maps of different difficulty.
* \#5 As a Game Designer I want several units of different skills.
* \#6 As a player I want to play against another player in local play.
* \#7 As a player I want to play against another player in a lan.
* \#8 As a Game Designer I want to have several paths to go through the player tower.
* \#9 As a Player, I want to select a map, and have enemies spawn and go towards the Player.

## Sprint 1 Task Backlog
- [#21](../issues/21) Investigate AI Pathfinding and map limits. *8 hours*
- [#22](../issues/22) Design tower placement method.
- [#23](../issues/23) Create a *Tower* prefab with basic tower atributes (range, damage, attack speed...). *6 hours*
- [#24](../issues/24) Create an *Enemy* prefab, and make it advance towards the Player. *4 hours*
- [#25](../issues/25) Create a *Home* prefab, which defines how the entity that the player defends behaves (health, etc) *4 hours*
- [#27](../issues/27) Create a *Projectile* prefab which will be used by towers. *4 hours*
- [#28](../issues/28) Make Enemies walk towards the Player. 
- [#29](../issues/29) Create a *Player* prefab, encapsulating all player stats, including but not limited to score, resource points. *4 hours*
- [#30](../issues/30) Create a basic map on a Scene and integrate other entities. *8 hours*
- [#31](../issues/31) Create spawn zone for enemies.
- [#43](../issues/43) Create a timer for control the waves.

# TEAM C
Scrum master: Renom Vilardell Sergi

## Epics
* \#1 As a player I want a welcome menu.
* \#2 As a player I want a HUD display to see my team status.
* \#3 As a player I want listen to music while I am playing.
* \#4 As a player I want to receive feedback when interactions occur in the game.

## Sprint 1 Task Backlog

- [#32](../issues/32) Make a "Loading Screen" for the game
- [#33](../issues/33) Assembly the menu with loading screen for initial menu
- [#34](../issues/34) Crear base para interfaz de juego.
- [#35](../issues/35) Creating the hud space where avatar will be placed.
- [#36](../issues/36) Creating the lower hud space.
- [#37](../issues/37) Creating the space where levels images will be displayed TeamC.
- [#38](../issues/38) Diseñar el espacio superior del HUD
- [#39](../issues/39) Diseñar imágenes necesarias para representar la vida
- [#40](../issues/40) Diseñar las imágnes necesarias para representar los créditos del jugador
- [#41](../issues/41)Diseñar las imágenes necesarias para representar el tiempo de la partida
- [#42](../issues/37)Integrar el diseño del hud de ventana
- [#44](../issues/44) Diseñar/crear fondo del menú
- [#45](../issues/45) Diseño menú de opciones de jugabilidad TeamC
- [#46](../issues/46) Assembly the Loading Screen into the Main Menu




