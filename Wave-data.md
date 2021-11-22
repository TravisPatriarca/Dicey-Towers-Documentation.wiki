This will show how wave data is stored

# Enemy object
```
"enemy" {
  "object": object,
  "type": enum,
  "delay": integer,
  "path": real,
  "health": integer
}
```
# An enemy type is an enum of four types
```
type {
  fire,
  water,
  earth,
  electric
}
```
# How an enemy is represented in the waveData array
```
global.levels[? global.currentLevel].waveData = [enemy, enemy, enemy, ..., enemy];
```