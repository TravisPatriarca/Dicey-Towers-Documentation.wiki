## Boss Waves

Determines when a boss will spawn and the stats it spawns with <br />

Wave data is stored within a map "BOSS_MAP"
```
BOSS_MAP <key, value> = BOSS_MAP <waveNum, bossStats(struct)>
```
```
```
struct {
    object: real,                                //enemy object (oEnemyFreezer, oEnemySwapper, ect)
    hp: integer,                                 //enemy health
}
```