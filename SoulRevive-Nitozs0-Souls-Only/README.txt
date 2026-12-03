SoulRevive by _Nitozs0
Target: Paper 1.21.11 / Java 21

SOUL SYSTEM ONLY
- First death: player respawns as Spectator. Throw that player's head and a Heavy Core onto Soul Fire to revive.
- Second death: throw that player's head and a Netherite Block onto Soul Fire to revive.
- Third death: permanent name ban.
- A lightning effect appears at the Soul Fire and the revived player returns at that location.
- Multiple players are tracked independently.
- /soul reset <player>
- /soul reset @a

The head must be the automatically dropped player head belonging to the dead player.
Any nearby player may complete the offering. No team system, team commands, or trading system is included.
Data is stored in plugins/SoulRevive/data.yml.

BUILD
Use Java 21 and Maven:
  mvn clean package
The plugin JAR will be created in target/SoulRevive-1.0.0.jar.

Note: The source targets the Paper 1.21.11 API. A Maven compilation and live-server test were not run in the authoring environment.
