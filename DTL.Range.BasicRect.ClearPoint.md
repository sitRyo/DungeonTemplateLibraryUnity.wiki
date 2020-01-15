```cs
BasicRect ClearPoint()
```

## 概要
描画始点座標(X,Y)を消去する。

## 戻り値
(1) 自分自身の**参照値**を返す。

## 例外
投げない

### Example
```cs
var matrix = new int[10, 10];
Border border = new Border(5);
border.SetPoint(1, 2);
border.Draw(matrix);
border.ClearPoint();
border.Draw(matrix);
new OutputConsole().Draw(matrix);
```

### Output

```
5 5 5 5 5 5 5 5 5 5 
5 0 0 0 0 0 0 0 0 5 
5 5 5 5 5 5 5 5 5 5 
5 5 0 0 0 0 0 0 0 5 
5 5 0 0 0 0 0 0 0 5 
5 5 0 0 0 0 0 0 0 5 
5 5 0 0 0 0 0 0 0 5 
5 5 0 0 0 0 0 0 0 5 
5 5 0 0 0 0 0 0 0 5 
5 5 5 5 5 5 5 5 5 5 
```