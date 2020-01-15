```cs
BasicRect ClearValue()
```

## 概要
描画値を削除する。

## 戻り値
(1) 自分自身の**参照値**を返す。

## 例外
投げない

### Example
```cs
var matrix = new int[10, 10];
Border border = new Border(5);
border.SetWidth(2);
border.Draw(matrix);
border.ClearValue();
border.Draw(matrix);
new OutputConsole().Draw(matrix);
```

### Output

```
0 0 0 0 0 0 0 0 0 0 
0 0 0 0 0 0 0 0 0 0 
0 0 0 0 0 0 0 0 0 0 
0 0 0 0 0 0 0 0 0 0 
0 0 0 0 0 0 0 0 0 0 
0 0 0 0 0 0 0 0 0 0 
0 0 0 0 0 0 0 0 0 0 
0 0 0 0 0 0 0 0 0 0 
0 0 0 0 0 0 0 0 0 0 
0 0 0 0 0 0 0 0 0 0 
```