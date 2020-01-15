```cs
// (1)
void Draw<TMatrixVar>(TMatrixVar[,] matrix)
```

## 概要
Matrixに描画する。

## 戻り値
(1) 返り値なし

## 例外
投げない

### Example
```cs
Border border = new Border(5);
var matrix = int[10, 10];
border.Create(matrix);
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