## バージョン 0.1.0以降
```cs
namespace DTL.Shape {
    public class HalfMixRect
}
```

# 概要
`HalfMixRect`とは **"Matrixの描画範囲に1/2の確率で1番目の描画値を設置し、残りの確率で2番目以降の描画値をランダムに設置する"** 機能を持つクラスである。

描画範囲の全てを必ず塗りつぶす。

## 継承
[**RectBaseWithIList<TDerived>**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.RectBaseWithIList) → HalfMixRect

## インターフェース
[**IDrawer\<int>**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Shape.IDrawer-Interface)

## コンストラクタ
|**Constructors**|**Descriptions**|**Version**|
|---|---|---|
|**HalfMixRect()**|Matrixの内容をそのまま出力するHalfMixRectのインスタンスを生成します。|v0.1.0|
|**HalfMixRect([DTL.Base.Coordinate2DimensionalAndLength2DimensionalmatrixRange](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Base.Coordinate2DimensionalAndLength2DimensionalmatrixRange) matrixRange, IList<int> drawValue)**|描画値
を格納するリストと描画範囲を指定したHalfMixRectのインスタンスを生成します。|v0.1.0|