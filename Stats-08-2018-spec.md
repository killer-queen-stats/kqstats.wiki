# kqstats: New Events

New stats appear in 08-21-2018 beta build. You must be in beta to see the events -- they do not appear in release mode.

## Stats

- playerKill: victimX, victimY, killerPlayerNumber, victimPlayerNumber, victimType
  - victimType is "Worker", "Soldier", "Queen"
- blessMaiden: x,y,team
  - x,y is the position of the maiden
  - team is "Red" or "Blue"
- reserveMaiden: x,y,playerNumber
  - x,y is the position of the maiden
  - Triggered when you assume the maiden berry holding position
- unreserveMaiden: x,y,playerNumber
  - x,y is the position of the maiden
  - Triggered when you leave the maiden berry holding position, either on your own or by a glance
- useMaiden: x,y,type,playerNumber
  - x,y is the position of the maiden
  - Triggered when you come out of the maiden (animation is complete)
  - type is "maiden_speed" or "maiden_wings"
- glance: playerNumber1, playerNumber2
  - playerNumber1 is whoever is moving faster
  - If they're both going the same speed, the character with the lower number is playerNumber1
- carryFood: playerNumber
  - Triggered when drone picks up berry
  - No x,y position on this one :(
- gamestart: mapName, cabOrientation, float, boolean
  - float seems to always be 0 (perhaps game duration but since the game just began it's 0)
  - Triggered after the "3, 2, 1" countdown
  - mapName is "map_day", map_night", "map_dusk"
    - Both bonus maps are also "day_map" >.>
  - cabOrientation is "False" for blue on left, "True" for blue on right
  - Doesn't trigger on attract mode
    - You can use this to filter out attract mode, as it still fires playernames event
- gameend: mapName, boolean, gameDuration, boolean
  - gameDuration is in seconds, timer starts after "3, 2, 1" at beginning of game (when map opens up)
  - See gamestart event for mapName values
- victory: team,victoryType
  - team is "Blue" or "Gold"
  - victoryType is "military", "snail", "economic"
- spawn: playerNumber, isAI
  - Triggered only the first time the character spawns in a game
    - Triggered once for first time bot (if bot spawns), and then once for first time real player
  - isAI is "True" or "False"
- getOnSnail: x,y,playerNumber
  - Key is actually "getOnSnail: "
- getOffSnail: x,y,playerNumber
  - Key is actually "getOffSnail: "
- snailEat: x,y,playerNumberEater,playerNumberEaten
  - Triggered at the beginning of the eating animation
- snailEscape: x,y,playerNumber
  - Triggered immediately when the drone escapes (i.e. snail rider is killed)
- berryDeposit: x,y,playerNumber
  - x,y _seems_ to be position of the player when they enter berry deposit animation
- berryKickIn: x,y,PlayerNumber
  - Unsure what x,y pos is

## Map coordinates

### Day

Warrior gates:

- Left: 560,260
- Center: 960,500
- Right: 1360,260

Speed gates:

- Left: 410,860
- Right: 1510,860

### Night

Warrior gates:

- Left: 700,260
- Center: 960,700
- Right: 1220,260

Speed gates:

- Left: 170,740
- Right: 1750,740

### Dusk

Warrior gates:

- Left: 310,620
- Center: 960,140
- Right: 1610,620

Speed gates:

- Left: 340,140
- Right: 1580,140

### Warrior Bonus

Warrior gates:

- Left: 400,20
- Center: 960,580
- Right: 1520,20

Speed gates:

- Center: 960,20

## TO-DO

- Find a way to differentiate bonus maps from day map
  - Any of these would do: snail y pos, gate pos, number of queen kills to military victory (queens have 5 lives)
- Determine the x,y pos of the berry holes and snail
  - Seems like x,y of berryDeposit is the position of the drone when they enter the animation, not the position of the hole. We can do some sort of range checking to figure out which hole it is.
- Determine what the x,y of berryDeposit and berryKickIn are
- See if new playerKill is incompatible with old playerKill
  - Especially on killing snail rider -- is the y pos different?
  - Also check y pos on drones standing at certain platform heights

## Questions

- Does unreserveMaiden trigger when the drone is killed?

​               