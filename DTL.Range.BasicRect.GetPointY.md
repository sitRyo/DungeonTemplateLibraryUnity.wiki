```cs
// (1)
uint GetPointY()
// (2)
BasicRect GetPointY(ref uint value)
```

## 概要
描画始点座標Yを取得する。

## 戻り値
(1) 戻り値の型は`uint`である。<br>
(2) 戻り値はBasicRectの**参照値**である。

## 例外
投げない

### Example
```cs
Border border = new Border(5);
var matrix = new int[10, 10];
border.SetPointX(3).SetPointY(4);
Debug.Log(border.GetPointX());
Debug.Log(border.GetPointY());
border.Draw(matrix);
new OutputConsole().Draw(matrix);
```

### Output

```
3
4
0 0 0 0 0 0 0 0 0 0 
0 0 0 0 0 0 0 0 0 0 
0 0 0 0 0 0 0 0 0 0 
0 0 0 0 0 0 0 0 0 0 
0 0 0 5 5 5 5 5 5 5 
0 0 0 5 0 0 0 0 0 5 
0 0 0 5 0 0 0 0 0 5 
0 0 0 5 0 0 0 0 0 5 
0 0 0 5 0 0 0 0 0 5 
0 0 0 5 5 5 5 5 5 5 
```