```cs
BasicRect ClearWidth()
```

## 概要
描画横幅Wを消去を消去する。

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
border.ClearWidth();
border.Draw(matrix);
new OutputConsole().Draw(matrix);
```

### Output

```
5 5 5 5 5 5 5 5 5 5 
5 5 0 0 0 0 0 0 0 5 
5 5 0 0 0 0 0 0 0 5 
5 5 0 0 0 0 0 0 0 5 
5 5 0 0 0 0 0 0 0 5 
5 5 0 0 0 0 0 0 0 5 
5 5 0 0 0 0 0 0 0 5 
5 5 0 0 0 0 0 0 0 5 
5 5 0 0 0 0 0 0 0 5 
5 5 5 5 5 5 5 5 5 5 
```