# 概要
T型のMatrixに値を描画するためのメソッドを定義します。

## バージョン 0.1.0以降
```cs
public interface DTL.Shape.IDrawer<in TMatrixVar>
```

## プロパティ
なし

## メソッド
|**Modifier & Type**|**Name**|**Descriptions**|
|:---|:---|:---|
|**bool**|[**Draw(TMatrixVar[,])**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Shape.IDrawer-Interface.Draw)|Matrixに描画する|
|**int[,]**|[**Create(TMatrixVar[,])**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Shape.IDrawer-Interface.Create)|Matrixに描画して, 返り値としてMatrixを返す|

## 拡張メソッド
なし

## ソース
[**IDrawer\<T>**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/blob/v2018.1.3/Assets/DungeonTemplateLibrary/Scripts/Shape/IDrawer.cs)