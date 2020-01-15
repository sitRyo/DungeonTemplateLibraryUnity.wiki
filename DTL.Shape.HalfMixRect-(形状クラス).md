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
|**HalfMixRect([IList\<int>](https://docs.microsoft.com/ja-jp/dotnet/api/system.collections.generic.ilist-1?view=netframework-4.8) drawValue)**|描画値を格納するリストを指定したHalfMixRectのインスタンスを生成します。|v0.1.0|
|**HalfMixRect([DTL.Base.Coordinate2DimensionalAndLength2DimensionalmatrixRange](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Base.Coordinate2DimensionalAndLength2DimensionalmatrixRange) matrixRange, [IList\<int>](https://docs.microsoft.com/ja-jp/dotnet/api/system.collections.generic.ilist-1?view=netframework-4.8) drawValue)**|描画値を格納するリストと描画範囲を指定したHalfMixRectのインスタンスを生成します。|v0.1.0|

## プロパティ
|**Name**|**Accessibility**|**Descriptions**|**Version**|
|---|---|---|---|
|[**IList\<int>**](https://docs.microsoft.com/ja-jp/dotnet/api/system.collections.generic.ilist-1?view=netframework-4.8)|public get, protected set|描画値|v0.1.0|
|**uint startX**|public get, protected set|描画の開始点X|v0.1.0|
|**uint startY**|public get, protected set|描画の開始点Y|v0.1.0|
|**uint width**|public get, protected set|描画横幅W|v0.1.0|
|**uint height**|public get, protected set|描画縦幅H|v0.1.0|

## メソッド
### **描画範囲取得/描画値取得**
|**Name**|**Descriptions**|**Version**|
|---|---|---|
|[**GetPointX**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.GetPointX)|描画始点座標Xを取得|v0.1.0|
|[**GetPointY**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.GetPointY)|描画始点座標Yを取得|v0.1.0|
|[**GetWidth**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.GetWidth)|描画横幅Wを取得|v0.1.0|
|[**GetHeight**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.Getheight)|描画縦幅Hを取得|v0.1.0|

### 描画範囲指定/描画値指定

|**Name**|**Descriptions**|**Version**|
|:---|:---|:---|
|[**SetPointX**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.SetPointX)|描画始点座標Xを指定|v0.1.0|
|[**SetPointY**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.SetPointY)|描画始点座標Yを指定|v0.1.0|
|[**SetWidth**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.SetWidth)|描画横幅Wを指定|v0.1.0|
|[**SetHeight**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.SetHeight)|描画縦幅Hを指定|v0.1.0|
|[**SetPoint**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.SetWidth)|描画始点座標(X,Y)を指定|v0.1.0|
|[**SetRange**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.SetRange)|描画範囲(X,Y,W,H)を指定|v0.1.0|
|**SetValue**|描画値を指定|v0.1.0|

### 描画範囲消去/描画値消去

|名前|説明|対応バージョン|
|:---|:---|:---|
|[**ClearPointX**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.ClearPointX)|描画始点座標Xを消去|v0.1.0|
|[**ClearPointY**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.ClearPointY)|描画始点座標Yを消去|v0.1.0|
|[**ClearWidth**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.ClearWidth)|描画横幅Wを消去|v0.1.0|
|[**ClearHeight**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.ClearHeight)|描画縦幅Hを消去|v0.1.0|
|[**ClearPoint**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.ClearPoint)|描画始点座標(X,Y)を消去|v0.1.0|
|[**ClearRange**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.ClearRange)|描画範囲(X,Y,W,H)を消去|v0.1.0|
|**ClearValue**|描画値を消去|v0.1.0|
|**Clear**|描画値と描画範囲を消去|v0.1.0|

## Examples(C#)
```cs
using System.Collections.Generic;
using DTL.Console;
using DTL.Shape;
using UnityEngine;

public class HalfMixRectGenerator : MonoBehaviour {
    public int width = 40;
    public int height = 40;
    public List<int> outputList = new List<int>();

    private HalfMixRect halfMixRect;

    void Start () {
        var matrix = new int[height, width];
        halfMixRect = new HalfMixRect(outputList);
        halfMixRect.Draw(matrix);
        new OutputConsole().Draw(matrix);
    }
}
```

## Output
```
0 3 4 5 0 0 4 0 0 3 0 0 3 0 0 1 3 0 0 0 0 3 0 0 2 3 0 2 0 0 0 0 0 0 0 2 0 2 0 3 
0 5 2 4 1 0 0 0 0 1 1 0 5 1 0 0 0 0 0 4 4 0 0 0 0 4 0 0 5 1 0 5 5 0 1 4 0 0 4 0 
0 0 2 0 0 0 0 5 0 0 0 5 3 0 0 5 0 0 4 0 0 0 0 0 5 0 3 0 0 0 5 5 4 0 2 3 4 5 0 2 
0 5 3 1 0 0 0 0 0 3 0 1 0 0 0 1 2 0 0 0 0 1 0 0 3 0 0 5 2 4 0 0 2 0 5 0 0 0 0 4 
0 0 0 0 5 1 0 0 1 0 4 0 3 2 0 0 4 0 0 0 0 0 3 4 4 0 0 5 2 1 0 0 0 2 0 5 0 3 0 1 
0 5 2 0 1 0 0 0 0 0 3 0 1 0 0 0 2 1 0 0 0 0 5 4 0 5 0 0 4 0 0 0 2 0 5 1 3 0 1 0 
3 0 2 0 0 0 5 0 0 4 1 0 2 0 4 1 2 0 1 4 4 4 1 0 0 2 4 5 0 3 4 0 2 3 3 0 0 0 3 0 
5 0 4 0 1 1 5 0 0 0 0 0 0 0 1 0 0 0 0 0 0 2 0 0 0 5 4 2 2 4 0 1 4 0 0 0 0 0 0 0 
0 0 2 0 5 4 0 0 3 0 0 4 3 0 0 5 4 0 0 0 0 0 5 4 0 4 3 0 0 0 0 2 0 0 0 0 0 4 0 5 
0 0 1 1 2 0 0 0 0 0 5 0 1 0 0 0 0 0 1 0 4 1 1 3 0 5 2 0 1 0 0 0 0 0 0 4 1 0 0 1 
3 4 1 3 0 1 2 0 4 0 0 0 1 1 0 1 3 5 3 3 5 0 0 0 3 4 0 3 2 0 0 2 3 2 0 4 0 3 0 0 
0 2 2 0 5 0 0 2 0 0 0 4 3 0 1 3 0 1 1 0 0 0 5 0 2 0 0 0 5 0 0 0 0 1 3 3 0 0 0 0 
0 3 0 0 0 2 5 4 0 0 3 0 5 0 5 0 0 0 0 0 0 0 0 0 0 5 0 0 1 0 0 0 0 3 0 4 4 0 0 0 
3 1 3 2 4 5 3 3 4 0 0 0 0 4 2 0 3 0 0 0 4 0 0 0 0 1 0 0 5 0 0 3 0 0 0 2 2 0 0 0 
0 0 0 1 0 3 3 5 0 0 0 2 5 0 5 2 0 0 4 4 0 0 0 0 3 0 3 0 3 0 0 0 0 0 3 2 0 0 0 0 
0 4 0 0 0 5 0 0 0 0 0 2 3 0 1 2 3 0 0 2 5 5 1 0 0 4 2 0 1 0 4 0 0 1 0 5 0 4 0 0 
0 0 0 0 0 1 0 3 5 1 0 1 5 0 0 0 0 4 5 0 0 3 0 0 0 4 0 4 1 0 4 2 3 5 0 1 3 3 4 0 
1 0 0 0 3 5 3 2 0 0 0 4 0 3 0 3 0 0 3 0 0 0 4 4 0 0 0 2 5 0 0 0 0 0 2 1 0 1 0 0 
0 4 1 0 0 0 0 4 0 4 4 5 0 4 5 0 0 0 0 0 1 1 0 3 2 0 2 4 0 0 5 4 1 0 4 4 0 0 3 3 
0 0 0 0 0 0 0 0 0 0 0 0 4 4 1 0 3 0 1 2 0 1 0 0 0 0 0 0 0 0 0 2 0 0 0 0 2 0 0 0 
0 0 5 5 1 0 0 0 3 1 1 2 0 0 0 0 2 1 0 0 0 0 0 5 5 2 0 0 4 5 4 3 0 0 0 0 2 4 5 2 
0 0 2 0 0 2 3 0 0 0 0 0 0 0 1 4 0 0 5 0 0 3 0 2 0 4 0 3 0 0 0 0 0 3 0 3 0 0 5 0 
2 0 0 0 0 0 4 3 2 1 1 0 0 0 1 0 0 0 0 0 0 0 1 0 0 0 3 2 1 5 0 0 0 5 5 0 1 1 4 0 
2 0 2 4 5 0 3 2 5 1 0 0 0 3 0 0 0 0 0 0 5 0 3 0 0 0 0 5 0 2 0 0 1 0 0 1 0 5 2 0 
0 3 0 4 3 0 4 0 0 2 0 0 1 0 3 4 0 0 1 0 5 2 0 0 4 0 0 0 3 2 3 0 0 0 0 0 3 5 3 0 
0 0 0 3 1 0 3 5 5 0 2 5 2 0 0 5 1 1 0 0 0 1 0 0 3 1 0 2 0 0 0 4 0 3 0 0 3 0 0 0 
0 0 0 0 5 0 3 5 3 0 1 0 4 0 2 0 0 5 4 2 0 3 0 0 0 0 3 0 5 0 4 5 4 5 0 4 2 1 4 5 
2 4 4 0 0 0 0 0 0 4 0 3 0 5 3 1 2 3 1 5 2 2 5 0 0 0 0 3 0 4 0 4 0 0 2 5 1 2 2 2 
5 0 0 0 2 0 0 1 1 0 3 1 0 0 3 3 0 0 1 0 0 0 0 4 5 2 3 0 3 0 0 0 0 1 0 0 4 0 0 1 
0 4 1 0 3 0 3 0 0 0 0 2 5 0 0 0 0 4 0 0 0 0 1 2 1 0 0 0 0 1 0 0 0 5 2 4 0 1 0 0 
0 2 3 1 0 4 3 1 0 0 0 0 5 5 0 0 0 0 1 0 4 0 0 0 0 0 2 0 2 0 0 0 2 0 4 0 0 0 0 0 
2 0 2 0 0 0 1 0 2 3 0 0 3 2 0 0 0 4 1 0 0 1 0 5 0 3 0 0 1 0 0 0 3 5 0 5 0 0 0 4 
2 0 2 4 0 1 1 0 0 0 2 2 1 0 0 0 0 2 0 2 0 0 0 0 0 2 0 0 0 0 0 2 4 0 0 0 4 0 0 0 
0 0 0 0 0 0 4 0 1 2 0 0 4 5 1 0 1 0 5 0 0 0 0 1 0 0 0 0 0 3 3 0 0 0 0 0 4 0 5 1 
0 5 2 0 0 0 0 0 4 0 3 0 0 3 0 2 0 1 2 0 0 0 5 3 0 3 0 0 0 5 0 0 0 0 0 0 0 3 0 0 
0 0 0 3 0 3 0 4 1 0 3 0 0 0 0 0 0 0 5 0 0 3 0 0 0 1 0 4 0 4 5 0 0 2 0 0 1 5 0 0 
0 0 3 0 0 3 0 0 0 2 1 0 0 5 0 0 0 0 0 2 3 0 1 2 0 2 0 0 0 0 1 2 1 0 0 0 5 5 3 0 
0 0 0 0 2 0 0 4 0 0 0 0 0 0 0 3 0 5 0 0 0 1 2 0 0 3 0 0 0 4 2 0 0 0 3 0 0 0 0 5 
0 0 5 0 0 5 4 0 3 4 2 0 0 0 3 3 0 0 0 0 0 0 0 0 5 4 5 0 0 0 0 3 0 0 1 4 0 3 0 3 
0 0 0 3 0 5 2 0 1 0 0 0 5 5 0 0 0 0 0 0 3 0 5 0 2 0 0 0 0 0 1 0 2 0 0 0 0 0 4 5 
```
<img width="494" alt="ApiHalfMixRect1" src="https://user-images.githubusercontent.com/37650565/71712653-7c3bb700-2e49-11ea-8d9b-b49b303d3148.png">
