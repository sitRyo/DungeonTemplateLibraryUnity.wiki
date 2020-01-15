```cs
// (1)
uint GetWidth()
// (2)
BasicRect GetWidth(ref uint value)
```

## 概要
描画横幅Wを取得する

## 戻り値
(1) 戻り値の型は`uint`である。<br>
(2) 引数にwidthを代入して, 戻り値としてBasicRectの**参照値**を返す。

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