```cs
// (1)
BasicRect SetValue(int value)
```

## 概要
描画値を指定する。

## 戻り値
(1) 自分自身の**参照値**を返す。

## 例外
投げない

### Example
```cs
Border border = new Border(5);
border.SetValue(2).Draw(matrix);
new OutputConsole().Draw(matrix);
```

### Output

```
2 2 2 2 2 2 2 2 2 2 
2 0 0 0 0 0 0 0 0 2 
2 0 0 0 0 0 0 0 0 2 
2 0 0 0 0 0 0 0 0 2 
2 0 0 0 0 0 0 0 0 2 
2 0 0 0 0 0 0 0 0 2 
2 0 0 0 0 0 0 0 0 2 
2 0 0 0 0 0 0 0 0 2 
2 0 0 0 0 0 0 0 0 2 
2 2 2 2 2 2 2 2 2 2 
```