```cs
// (1)
BasicRect GetValue(ref uint value)
```

## 概要
描画立幅Hを取得する

## 戻り値
(1) 引数にdrawValueを代入して, 戻り値として自分自身の**参照値**を返す。

## 例外
投げない

### Example
```cs
Border border = new Border(5);
var matrix = new int[10, 10];
int value = 0;
border.GetValue(ref value).Draw(matrix);
Debug.Log(value);
```

### Output

```
5
```