```cs
// (1)
BasicRect SetPointX(uint value)
```

## 概要
描画始点座標Xを指定

## 戻り値
(1) 自分自身の**参照値**を返す。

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