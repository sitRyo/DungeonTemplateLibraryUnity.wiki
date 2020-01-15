# API reference

## [Type] Terrain Generation🌏 

### [・FractalIsland](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Shape.FractalIsland-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

```cs
DTL.Shape.FractalIsland(minValue, altitude, addAltitude).Draw(matrix)
```
|HeightValue|
|---|
|minValue ~ (altitude + addAltitude)|

![コメント 2020-01-15 080530](https://user-images.githubusercontent.com/37650565/72390367-e61f5f00-376d-11ea-99c8-7b68c77c6ffd.png)

### [・PerlinIsland](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Shape.PerlinIsland-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

```cs
DTL.Shape.PerlinIsland(frequency, octaves, maxHeight, minHeight).Draw(matrix)
```

|HeightValue|
|---|
|minHeight ~ maxHeight|

![コメント 2019-11-03 193644](https://user-images.githubusercontent.com/37650565/72233454-d3d8e000-360a-11ea-8ac0-79af0fbb9168.png)

### [・PerlinSolitaryIsland](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Shape.PerlinSolitaryIsland-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

```cs
DTL.Shape.PerlinSolitaryIsland(truncatedProportion, mountainProportion, frequency, octaves, minHeight, maxHeight).Draw(matrix);
```

|HeightValue|
|---|
|minHeight ~ maxHeight|

![PerlinSolitaryIsland](https://user-images.githubusercontent.com/37650565/72405411-167df200-379c-11ea-8212-d512c10dc247.png)

### [・DiamondSquareAverageIsland](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Shape.DiamondSquareAverageIsland-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

```cs
DTL.Shape.DiamondSquareAverageIsland(minValue, altitude, addAltitude).Draw(matrix);
```

|HeightValue|
|---|
|minValue ~ (altitude + addAltitude)|

![DiamondSquareAverageIsland2](https://user-images.githubusercontent.com/37650565/72406336-37941200-379f-11ea-8066-1e84c7861844.png)

### [・DiamondSquareAverageCornerIsland](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Shape.DiamondSquareAverageCornerIsland-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

```cs
DTL.Shape.DiamondSquareAverageCornerIsland(minValue, altitude, addAltitude).Draw(matrix);
```

|HeightValue|
|---|
|minValue ~ (altitude + addAltitude)|

![IMG_0185](https://user-images.githubusercontent.com/37650565/71711243-6f1bc980-2e43-11ea-900b-ed302dd50a1e.JPG)

