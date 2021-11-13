# Surface draw order
```
1. global.pauseSurf                   //draws surfaces for the pause menu
2. global.gui0Surf                    //draws all ui elements that are below the light
4. global.gui1Surf                    //draws ui elements above the light
5. global.gui2Surf                    //draw ui elements above the light, is affected my lights lerp
```