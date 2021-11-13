## Level Object

Access level data using global.level[? uuid]. <br />
global.currentLevel contains the current level uuid.


```
level {
    uuid: string,                               //Unique id
    name: string,                               //Name
    background: image,                          //Background image
    icon: image, //deprecated                   //Selection preview image               
    data: , //deprecated                        //Wave data file
    paths: array[real],                         //Array of paths
    boards: array[board],                       //Array of board structs
    lights: array[lights],                      //Array of light structs
    isTutorial: boolean,                        //Is it a tutorial level
    waveData: array,                            //Data for spawning waves
    options: map,                               //Map of level settings
    enemySaveData: JSON,                        //Save data for enemy locations, health, type, ect
    boardSaveData JSON,                         //Save data for board towers, obstacles, types, ect
    health: integer,                            //Level health
    money: integer,                             //Level money
    rollCost: integer,                          //Roll cost
    bombCost: integer,                          //Bomb cost
    wave: integer,                              //Current wave
    index: integer,                             //Current wave index
    waveTimer: float,                           //Current wave timer value
    wavePause: boolean,                         //Is wave paused
    gameSave: boolean,                          //Is this level saved
    saveTime
    stats: struct,                              //Struct containing level stats
}
```
```
board {
    xCells: integer,                             //Number of x cells
    yCells: integer,                             //Number of y cells
    xPos: integer,                               //Board x position
    yPos: integer,                               //Board y position
    range: object,                               //Board range
    positionGrid: grid[coords],                  //A grid of all board position
    towerGrid: grid,                             //A grid of all board towers
    dropTowerPosList: list,                      //A list of drop tower positions
    enemyList: list,                             //A list of enemies within board range
}
```
```
coords {
    xPos: float,                                 //X position
    yPos: float,                                 //Y position
}
```
```
range {
    rangeX: integer,                             //X origin
    rangeY: integer,                             //Y origin
    rangeWidth: integer,                         //Width
    rangeHeight: integer,                        //Height
    col: rgb,                                    //Range colour (optional)
}
```
```
stats {
    enemiesKilled: integer,                      //Amount of enemies killed
    shotsFired: integer,                         //Amount of shots fired
    moneyEarned: integer,                        //Amount of money earned
}
```