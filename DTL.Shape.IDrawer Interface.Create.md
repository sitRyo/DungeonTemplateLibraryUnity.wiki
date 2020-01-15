```cs
// (1)
TMatrixVar[,] Create<TMatrixVar>(TMatrixVar[,] matrix)
```

## 概要
Matrixに描画してMatrixを返す	

## 戻り値
(1) Matrixを返す。

## 例外
投げない

### Example
```cs
Border border = new Border(5);
var matrix = border.Create(new int[10, 10]);
new OutputConsole().Draw(matrix);
```

### Output

```
5 5 5 5 5 5 5 5 5 5 
5 0 0 0 0 0 0 0 0 5 
5 0 0 0 0 0 0 0 0 5 
5 0 0 0 0 0 0 0 0 5 
5 0 0 0 0 0 0 0 0 5 
5 0 0 0 0 0 0 0 0 5 
5 0 0 0 0 0 0 0 0 5 
5 0 0 0 0 0 0 0 0 5 
5 0 0 0 0 0 0 0 0 5 
5 5 5 5 5 5 5 5 5 5 
```