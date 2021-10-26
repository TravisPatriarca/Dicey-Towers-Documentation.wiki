## Level Object
```
level {
    uuid: string,
    name: string,
    background: image,
    icon: image, //deprecated 
    data: ,
    paths: array[real],
    boards: array[board],
    lightScale: integer,
    isTutorial: boolean,
}
```
```
board {
    xCell: integer,
    yCell: integer,
    range: object,
}
```
```
range {
    rangeX: integer,
    rangeY: integer,
    rangeWidth: integer,
    rangeHeight: integer,
    col: rgb,
}
```