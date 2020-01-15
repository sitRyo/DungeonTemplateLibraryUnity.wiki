## バージョン 0.1.0以降
```cs
namespace DTL.Shape {
    public class CellularAutomatonMixIsland
}
```

# 概要
`CellularAutomatonMixIsland`とは **"Matrixの描画範囲に1/2の確率で1番目の描画値を設置し、残りの確率で2番目以降の描画値をランダムに設置し、セルオートマトンを指定回数行う"** 機能を持つクラスである。

描画範囲の全てを必ず塗りつぶす

## 継承
なし

## インターフェース
[**IDrawer\<int>**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Shape.IDrawer-Interface)

## コンストラクタ
|**Constructors**|**Descriptions**|**Version**|
|---|---|---|
|**CellularAutomatonMixIsland()**|Matrixの内容をそのまま出力するCellularAutomatonMixIslandのインスタンスを生成します。|v0.1.0|
|**CellularAutomatonMixIsland(uint loopNum, [IList<int>](https://docs.microsoft.com/ja-jp/dotnet/api/system.collections.generic.ilist-1?view=netframework-4.8) list)**|描画値とセルオートマトンの回数を指定したCellularAutomatonMixIslandのインターフェースを生成します。|v0.1.0|
|**CellularAutomatonMixIsland([DTL.Base.Coordinate2DimensionalAndLength2DimensionalmatrixRange](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Base.Coordinate2DimensionalAndLength2DimensionalmatrixRange), uint loopNum, [IList<int>](https://docs.microsoft.com/ja-jp/dotnet/api/system.collections.generic.ilist-1?view=netframework-4.8) list)**|描画範囲と描画値, セルオートマトンの回数を指定したCellularAutomatonMixIslandのインスタンスを生成します。|v0.1.0|

## プロパティ
なし

## メソッド
### **描画範囲取得/描画値取得**
|**Name**|**Descriptions**|**Version**|
|---|---|---|---|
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

### 描画範囲消去/描画値消去

|名前|説明|対応バージョン|
|:---|:---|:---|
|[**ClearPointX**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.ClearPointX)|描画始点座標Xを消去|v0.1.0|
|[**ClearPointY**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.ClearPointY)|描画始点座標Yを消去|v0.1.0|
|[**ClearWidth**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.ClearWidth)|描画横幅Wを消去|v0.1.0|
|[**ClearHeight**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.ClearHeight)|描画縦幅Hを消去|v0.1.0|
|[**ClearPoint**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.ClearPoint)|描画始点座標(X,Y)を消去|v0.1.0|
|[**ClearRange**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.ClearRange)|描画範囲(X,Y,W,H)を消去|v0.1.0|
|[**ClearValue**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.RectBaseWithValue.ClearValue)|描画値を消去|v0.1.0|

## インターフェースの実装
|**Name**|**Descriptions**|**Version**|
|---|---|---|
|**[Draw(int[,])](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Shape.IDrawer-Interface.Draw)**|Matrixに描画する|v0.1.0|
|**[Create(int[,])](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Shape.IDrawer-Interface.Create)**|Matrixに描画してMatrixを返す|v0.1.0|

## Examples (C#)
```cs
using System.Collections.Generic;
using UnityEngine;
using DTL.Shape;
using DTL.Console;

public class CellularAutomatonMixIslandGenerator : MonoBehaviour {

	public int width = 50;
	public int height = 50;
        public uint loopNum = 5;
	public List<int> list = new List<int>();
        CellularAutomatonMixIsland cellularAutomatonMixIsland;

	void Start () {
            var matrix = new int[height, width];
            cellularAutomatonMixIsland = new CellularAutomatonMixIsland(loopNum, list);
            cellularAutomatonMixIsland.Draw(matrix);
            new OutputConsole().Draw(matrix);
	}
}

```

## Output
```
0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 
0 1 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 
0 0 0 0 0 1 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 4 0 0 0 0 3 0 3 3 3 0 
0 0 0 0 0 1 0 0 0 0 0 0 0 0 0 0 0 0 0 0 4 4 0 0 0 0 3 3 3 3 0 0 
0 0 0 0 0 1 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 3 3 3 3 3 0 
0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 3 0 0 5 0 0 0 0 0 1 0 0 0 3 0 
0 0 0 4 0 0 0 0 0 0 0 0 0 0 0 4 3 3 5 0 0 0 0 1 0 0 1 0 0 0 3 0 
0 4 4 4 4 4 0 0 0 0 0 0 0 0 2 2 3 3 5 0 0 0 0 1 1 1 1 0 0 0 0 0 
0 4 4 4 4 0 0 0 0 0 0 0 4 2 2 0 0 0 0 0 0 0 0 1 1 1 0 0 0 0 0 0 
0 0 0 4 4 0 0 0 0 0 0 0 4 2 2 0 3 2 3 0 0 0 1 1 1 1 1 0 0 0 0 0 
0 0 0 0 0 0 0 0 0 0 0 0 0 2 0 0 0 2 0 3 3 0 1 1 1 0 1 0 0 0 0 0 
0 0 0 0 4 0 4 0 0 1 0 0 1 2 0 2 0 2 0 1 1 0 1 0 1 0 1 1 1 1 0 0 
0 0 5 4 4 4 4 4 1 1 0 0 0 2 0 0 0 0 0 1 1 0 1 0 0 0 0 1 1 0 0 0 
0 0 0 5 5 0 0 0 3 3 0 0 3 0 0 0 0 0 0 0 1 0 0 0 0 3 3 3 0 0 0 0 
0 0 0 0 4 0 0 0 0 3 3 3 3 0 0 0 3 3 3 0 0 0 0 0 0 0 3 0 0 0 0 0 
0 0 0 4 0 1 0 3 0 3 3 3 3 0 0 3 3 3 3 3 0 0 0 0 0 2 2 2 0 0 0 0 
0 0 0 0 0 1 0 3 3 3 1 3 3 3 3 3 3 3 3 3 0 0 0 0 0 2 2 2 2 0 0 0 
0 4 4 4 4 3 3 3 3 3 3 3 0 3 3 3 3 3 0 0 0 0 0 0 0 0 0 0 2 0 0 0 
0 4 0 3 4 1 1 3 3 3 1 0 0 0 3 5 3 3 0 4 0 0 0 0 0 0 0 0 0 0 0 0 
0 4 3 4 3 3 1 1 1 1 0 0 0 3 3 5 5 5 0 0 0 0 0 0 4 3 0 0 0 0 0 0 
0 0 0 0 3 3 3 1 3 0 0 0 0 3 3 5 5 5 5 5 0 0 0 0 0 0 0 0 0 0 0 0 
0 4 0 4 3 0 0 1 0 0 0 0 0 3 5 0 0 5 5 0 0 0 0 0 0 0 0 0 0 0 0 0 
0 0 0 0 0 0 0 1 0 0 0 0 0 0 0 0 0 0 5 5 0 0 0 0 0 0 0 0 0 0 0 0 
0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 
```
<img width="371" alt="ApiCellularAutomatonMixIsland1" src="https://user-images.githubusercontent.com/37650565/71674971-148d5980-2dc0-11ea-8eed-a7bea9355e8d.png">
