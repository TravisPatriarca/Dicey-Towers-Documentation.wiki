## Level Object
```
level {
    uuid: string,                               //Unique id
    name: string,                               //Name
    background: image,                          //Background image
    icon: image, //deprecated                   //Selection preview image               
    data: , //deprecated                        //Wave data file
    paths: array[real],                         //Array of paths
    boards: array[board],                       //Array of board structs
    lightScale: integer,                        //Scale of the light
    isTutorial: boolean,                        //Is it a tutorial level
}
```
```
board {
    xCell: integer,                              //Number of x cells
    yCell: integer,                              //Number of y cells
    xPos: integer,                               //Board x position
    yPos: integer,                               //Board y position
    range: object,                               //Board range
}
```
```
range {
    rangeX: integer,                              //X origin
    rangeY: integer,                              //Y origin
    rangeWidth: integer,                          //Width
    rangeHeight: integer,                         //Height
    col: rgb,                                     //Range colour (optional)
}
```