```cs
// (1)
void DrawNormalize(float[,] matrix);
```

## 概要
Matrixに描画する。

## 戻り値
(1) 返り値なし

## 例外
投げない

### Example
```cs
float[,] matrix = new float[64, 64];
ITerrainDrawer generator = new FractalIsland(10, 150, 75);
generator.DrawNormalize(matrix);
```