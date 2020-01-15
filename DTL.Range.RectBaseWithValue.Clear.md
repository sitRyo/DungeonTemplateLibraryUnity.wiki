```cs
BasicRect Clear()
```

## 概要
[**ClearValue**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.RectBaseWithValue.ClearValue)と[**ClearRange**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.ClearRange)を実行する。

## 戻り値
(1) 自分自身の**参照値**を返す。

## 例外
投げない

### Example
```cs
var matrix = new int[10, 10];
MatrixRange matrixRange = new MatrixRange(2, 3, 4, 5);

Border border = new Border(5);
border.SetRange(matrixRange);
border.Draw(matrix);
border.Clear();
border.Draw(matrix);
new OutputConsole().Draw(matrix);
```

### Output

```
0 0 0 0 0 0 0 0 0 0 
0 0 0 0 0 0 0 0 0 0 
0 0 0 0 0 0 0 0 0 0 
0 0 5 5 5 5 0 0 0 0 
0 0 5 0 0 5 0 0 0 0 
0 0 5 0 0 5 0 0 0 0 
0 0 5 0 0 5 0 0 0 0 
0 0 5 5 5 5 0 0 0 0 
0 0 0 0 0 0 0 0 0 0 
0 0 0 0 0 0 0 0 0 0
```