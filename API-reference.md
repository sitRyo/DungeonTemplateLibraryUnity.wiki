# API reference

[📜**DungeonTemplateLibarary Original Version's Api Reference Link is Here.**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/API-reference)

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

***

## [Type] Dungeon Generation🌏 
### [・RogueLike](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Shape.RogueLike-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

```cs
DTL.Shape.RogueLike(outsideWallId, insideWallId, roomId, entranceId, wayId, maxWay, roomRange, wayRange).Draw(matrix);
```

|Sample Value|Name|
|---|---|
|0|Outside Wall|
|1|Inside Wall|
|2|Room|
|3|Entrance|
|4|Way|

[![Unity](https://github.com/Kasugaccho/DungeonPicture/blob/master/Picture/Unity/Screenshot/rl540.gif)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/API-reference)


### [・SimpleRogueLike](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Shape.SimpleRogueLike-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

```cs
DTL.Shape.SimpleRogueLike(roomValue, roadValue, divisionMin, divisionRandMax, roomMinX, roomRandMaxX, roomMinY, roomRandMaxY).Draw(matrix);
```

|Value Name|Name|
|---|---|
|Default Value|Wall|
|Room Value|Empty|
|Road Value|Empty|

![SimpleRogueLike1](https://user-images.githubusercontent.com/37650565/71780776-25c9a680-300a-11ea-8453-9969c9e9099c.png)

### [・ClusteringMaze](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Shape.ClusteringMaze-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

```cs
DTL.Shape.ClusteringMaze(roadValue).Draw(matrix);
```
![ClusteringMaze1](https://user-images.githubusercontent.com/37650565/72414397-73d26d00-37b5-11ea-9956-275f951d2182.png)


***

## [Type] Common Generation🌏 
### [・AscendingOrder](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Shape.AscendingOrder-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

```cs
DTL.Shape.AscendingOrder(drawValue).Draw(matrix);
```

|Value Name|Name|
|---|---|
|Draw Value|First Value|

<img width="376" alt="ApiAscendingOrder1" src="https://user-images.githubusercontent.com/37650565/71654164-960aca80-2d73-11ea-9e6e-7ac2ddc4a758.png">

### [・Border](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Shape.Border-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

```cs
DTL.Shape.Border(drawValue).Draw(matrix);
```

|Value Name|Name|
|---|---|
|Draw Value|Border Value|

<img width="356" alt="ApiBorder1" src="https://user-images.githubusercontent.com/37650565/71671252-e99e0800-2db5-11ea-99dc-e2e0274ec061.png">

### [・BorderOdd](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Shape.BorderOdd-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

```cs
DTL.Shape.BorderOdd(drawValue).Draw(matrix);
```

|Value Name|Name|
|---|---|
|Draw Value|Border Value|

<img width="261" alt="ApiBorderOdd2" src="https://user-images.githubusercontent.com/37650565/71672090-574b3380-2db8-11ea-91dd-54e5cdeef5fa.png">

### [・HalfMixRect](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Shape.HalfMixRect-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

```cs
DTL.Shape.HalfMixRect(outputList).Draw(matrix);
```

|Value Name|Name|
|---|---|
|Output List|draw Lists|

<img width="494" alt="ApiHalfMixRect1" src="https://user-images.githubusercontent.com/37650565/71712653-7c3bb700-2e49-11ea-8d9b-b49b303d3148.png">

### [・RandomRect](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Shape.RandomRect-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

```cs
DTL.Shape.RandomRect(noiseValue, probability).Draw(matrix);
```

|Value Name|Name|
|---|---|
|Defalut Value|Empty|
|Noise Value|Noise|

![RandomRect1](https://user-images.githubusercontent.com/37650565/71777318-7547ac80-2fe1-11ea-92f9-9dd168fbb72a.png)

### [・RandomVoronoi](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Shape.RandomVoronoi-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

```cs
DTL.Shape.RandomVoronoi(voronoiNum, probability, trueColor, falseColor).Draw(matrix);
```

|Value Name|Name|
|---|---|
|False Color|1|
|True Color|0|

![RandomVoronoi1](https://user-images.githubusercontent.com/37650565/71777856-59e09f80-2fe9-11ea-8ecb-a651c0c515f1.png)
