```cs
// (1)
BasicRect SetRange(uint startX, uint startY, uint length)
// (2)
BasicRect SetRange(uint startX, uint startY, uint width, uint height)
// (3)
BasicRect SetRange(DTL.Base.Coordinate2DimensionalAndLength2Dimensional matrixRange)
```

## 概要
描画範囲を指定

## 戻り値
(1), (2), (3) 自分自身の**参照値**を返す。

## 例外
投げない

### Example
```cs
var matrix = new int[10, 10];
MatrixRange matrixRange = new MatrixRange(2, 3, 4, 5);

Border border = new Border(5);
border.SetRange(matrixRange);
border.Draw(matrix);
new OutputConsole().Draw(matrix);
```

### Output

```
5
5
5 5 5 5 5 0 0 0 0 0 
5 0 0 0 5 0 0 0 0 0 
5 0 0 0 5 0 0 0 0 0 
5 0 0 0 5 0 0 0 0 0 
5 5 5 5 5 0 0 0 0 0 
0 0 0 0 0 0 0 0 0 0 
0 0 0 0 0 0 0 0 0 0 
0 0 0 0 0 0 0 0 0 0 
0 0 0 0 0 0 0 0 0 0 
0 0 0 0 0 0 0 0 0 0 
```