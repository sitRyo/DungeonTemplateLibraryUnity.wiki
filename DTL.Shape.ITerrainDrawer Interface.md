# 概要
TerrainのHeightMapとして出力できるインターフェースを定義します。

## バージョン 0.1.0以降
```cs
public interface DTL.Shape.ITerrainDrawer
```

## プロパティ
なし

## メソッド
|**Modifier & Type**|**Name**|**Descriptions**|
|:---|:---|:---|
|bool|[**DrawNormalize**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Shape.ITerrainDrawer-Interface.DrawNormalize)|正規化したMatrixを生成する|
## 拡張メソッド
なし

## ソース
[**ITerrainDrawer\<T>**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/blob/v2018.1.3/Assets/DungeonTemplateLibrary/Scripts/Shape/ITerrainDrawer.cs)

## Todo
T型のマトリックスを受け取りHeightMapが入力されたMatrixを返すメソッド`float[,] CreateNormalize<T>(T[,] matrix)`の実装