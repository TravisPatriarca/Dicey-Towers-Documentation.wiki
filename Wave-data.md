This will show how wave data is stored
```
type {
  fire,
  water,
  earth,
  electric
}
```

```
"enemy" {
  "index": string,
  "type": enum,
  "delay": integer,
  "path": real,
  "health": integer
}
```

```
global.levels[? global.currentLevel].waveData = [enemy, enemy, enemy, ..., enemy];
```