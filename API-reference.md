# API reference

## [Type] Terrain Generation🌏 (Sample)

### [FractalIsland](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Shape.FractalIsland-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

```cpp
DTL.Shape.FractalIsland<shape_t>().draw(minValue, altitude, addAltitude)
```
|HeightValue|
|---|
|minValue ~ (altitude + addAltitude)|

![コメント 2020-01-15 080530](https://user-images.githubusercontent.com/37650565/72390367-e61f5f00-376d-11ea-99c8-7b68c77c6ffd.png)

### [PerlinIsland](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Shape.PerlinIsland-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

```cpp
DTL.Shape.PerlinIsland<shape_t>().draw(frequency, octaves, maxHeight, minHeight)
```

|HeightValue|
|---|
|minHeight ~ maxHeight|

![コメント 2019-11-04 174216](https://user-images.githubusercontent.com/37650565/72233456-d3d8e000-360a-11ea-9473-da16bee58342.png)
