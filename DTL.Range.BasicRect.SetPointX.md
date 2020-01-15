```cs
// (1)
BasicRect GetSetPointX(uint value)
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
border.SetWidth(5).SetHeight(5);
Debug.Log(border.GetWidth());
Debug.Log(border.GetHeight());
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