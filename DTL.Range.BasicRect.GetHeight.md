```cs
// (1)
uint GetHeight()
// (2)
BasicRect GetHeight()
```

## 概要
描画立幅Hを取得する

## 戻り値
(1) 戻り値の型は`uint`である。<br>
(2) 戻り値はBasicRectの**参照値**である。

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