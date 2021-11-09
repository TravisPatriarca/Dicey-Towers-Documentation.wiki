# Surface draw order
```
1. application_surface                //draws all non-ui elements
2. global.gui0Surf                    //draws all ui elements that are below the light
3. global.lightSurf                   //draws the light
4. global.gui1Surf                    //draws ui elements above the light
5. global.devSurf                     //draws the dev ui
6. global.consoleSurf                 //draws the console ui
```