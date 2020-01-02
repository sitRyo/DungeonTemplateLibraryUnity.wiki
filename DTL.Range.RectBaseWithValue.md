## バージョン 0.1.0以降
```cs
DTL.Range.RectBaseWithValue<TDerived> 
    : BasicRect<RectBaseWithValue<TDerived>> 
      where TDerived : RectBaseWithValue<TDerived>
```

# 概要
`RectBaseWithValue` は **"描画値を持つ四角形の基本クラス"** である。

## 継承
[**BasicRect\<TDerived>**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect) → DTL.Range.RectBaseWithValue

## コンストラクタ
|**Constructors**|**Descriptions**|**Version**|
|---|---|---|
|**RectBaseWithValue**|Matrixの内容をそのまま出力するRectBaseWithValueのインスタンスを生成します。|v0.1.0|
|**RectBaseWithValue(int drawValue)**|初期描画値を指定したRectBaseWithValueのインスタンスを生成します。|v0.1.0|
|**RectBaseWithValue(int drawValue, [DTL.Base.Coordinate2DimensionalAndLength2DimensionalmatrixRange](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Base.Coordinate2DimensionalAndLength2DimensionalmatrixRange)**|初期描画値と描画範囲を指定したRectBaseWithValueのインスタンスを生成します。|v0.1.0|
|**RectBaseWithValue(int drawValue, uint startX, uint startY, uint width, uint height)**|初期描画値と描画範囲を指定したRectBaseWithValueのインスタンスを生成します。|v0.1.0|

## メソッド
### **描画範囲取得/描画値取得**
|**Name**|**Descriptions**|**Version**|
|---|---|---|
|[**GetValue**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.RectBaseWithValue.GetValue)|描画値を取得|v0.1.0|

### 描画範囲指定/描画値指定

|**Name**|**Descriptions**|**Version**|
|:---|:---|:---|
|[**SetValue**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.RectBaseWithValue.SetValue)|描画値を指定|v0.1.0|

### 描画範囲消去/描画値消去

|名前|説明|対応バージョン|
|:---|:---|:---|
|[**ClearValue**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.RectBaseWithValue.ClearValue)|描画値を消去|v0.1.0|
|[**Clear**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.RectBaseWithValue.Clear)|描画範囲と描画値を消去|v0.1.0|
