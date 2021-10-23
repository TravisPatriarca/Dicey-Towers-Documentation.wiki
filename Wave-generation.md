| Data structure | Description |
| --- | --- |
| ENEMY_SPAWN_LIST | store all enemy object index (not bosses) |

## Generating possible enemies
Pseudo code
```
create a list for possible enemies

function (healthpool)
    clear list of possible enemies
    loop through all enemies in the game
        get enemyData for index
        if enemy hp <= healthpool and enemies unlock time <= current time
            add current index to list of possible enemies
        endif
    endloop
```
Actual code
```
possibleEnemies = ds_list_create();

function generate_possible_enemies(healthpool) {
	ds_list_clear(possibleEnemies);
	
	for(var i=0; i<ds_list_size(ENEMY_SPAWN_LIST); i++) {
		var enemyObj = ENEMY_SPAWN_LIST[| i];
		var enemyData = global.enemyData[? enemyObj];
		if (enemyData.hp <= healthpool && enemyData.unlockTime <= time) {
			ds_list_add(possibleEnemies, enemyObj);	
		}
	}
}
```