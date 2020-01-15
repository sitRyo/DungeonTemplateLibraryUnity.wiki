## バージョン 0.1.0以降
```cs
namespace DTL.Shape {
    public class BorderOdd
}
```

# 概要
`BorderOdd`とは **"Matrixの描画範囲の周囲1マスに描画値を設置し、描画範囲の列数が偶数の時[列数-2列目]のマスに描画値を設置し、行数が偶数の時[行数-2行目]のマスに描画値を設置する(※行/列は0から数える)"** 機能を持つクラスである。

描画範囲の全てを必ず塗りつぶすとは限らない **(Matrixの初期化が必要)**

## 継承
[**DTL.Base.RectBaseWithValue\<TDerived>**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.RectBaseWithValue) → **DTL.Shape.AscendingOrder**

## インターフェース
[**IDrawer\<int>**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Shape.IDrawer-Interface)

## コンストラクタ
|**Constructors**|**Descriptions**|**Version**|
|---|---|---|
|**BorderOdd()**|Matrixの内容をそのまま出力するBorderOddのインスタンスを生成します。|v0.1.0|
|**BorderOdd(int drawValue)**|初期描画値を指定したBorderOddのインスタンスを生成します。|v0.1.0|
|**BorderOdd(int drawValue, [DTL.Base.Coordinate2DimensionalAndLength2DimensionalmatrixRange](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Base.Coordinate2DimensionalAndLength2DimensionalmatrixRange) matrixRange)**|初期描画値と描画範囲を指定したBorderOddのインスタンスを生成します。|v0.1.0|
|**BorderOdd(int drawValue, uint startX, uint startY, uint width, uint height)**|初期描画値と描画範囲を指定したBorderOddのインスタンスを生成します。|v0.1.0|

## プロパティ
|**Name**|**Accessibility**|**Descriptions**|**Version**|
|---|---|---|---|
|**int drawValue**|public get, protected set|Matrixに描画する値|v0.1.0|
|**uint startX**|public get, protected set|描画の開始点X|v0.1.0|
|**uint startY**|public get, protected set|描画の開始点Y|v0.1.0|
|**uint width**|public get, protected set|描画横幅W|v0.1.0|
|**uint height**|public get, protected set|描画縦幅H|v0.1.0|

## メソッド### **描画範囲取得/描画値取得**
|**Name**|**Descriptions**|**Version**|
|---|---|---|
|[**GetPointX**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.GetPointX)|描画始点座標Xを取得|v0.1.0|
|[**GtPointY**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.GetPointY)|描画始点座標Yを取得|v0.1.0|
|[**GetWidth**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.GetWidth)|描画横幅Wを取得|v0.1.0|
|[**GetHeight**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.Getheight)|描画縦幅Hを取得|v0.1.0|
|[**GetValue**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.RectBaseWithValue.GetValue)|描画値を取得|v0.1.0|

### 描画範囲指定/描画値指定

|**Name**|**Descriptions**|**Version**|
|:---|:---|:---|
|[**SetPointX**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.SetPointX)|描画始点座標Xを指定|v0.1.0|
|[**SetPointY**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.SetPointY)|描画始点座標Yを指定|v0.1.0|
|[**SetWidth**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.SetWidth)|描画横幅Wを指定|v0.1.0|
|[**SetHeight**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.SetHeight)|描画縦幅Hを指定|v0.1.0|
|[**SetPoint**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.SetWidth)|描画始点座標(X,Y)を指定|v0.1.0|
|[**SetRange**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.SetRange)|描画範囲(X,Y,W,H)を指定|v0.1.0|
|[**SetValue**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.RectBaseWithValue.SetValue)|描画値を指定|v0.1.0|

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
|[**Clear**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.RectBaseWithValue.Clear)|描画範囲と描画値を消去|v0.1.0|

## インターフェースの実装
|**Name**|**Descriptions**|**Version**|
|---|---|---|
|**[Draw(int[,])](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Shape.IDrawer-Interface.Draw)**|Matrixに描画する|v0.1.0|
|**[Create(int[,])](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Shape.IDrawer-Interface.Create)**|Matrixに描画してMatrixを返す|v0.1.0|

## Examples (C#)
```cs
public class GenerateBorderOdd : MonoBehaviour {

    public int height = 16;
    public int width = 12;
    public int drawValue = 5;

    void Start () {
        BorderOdd borderOdd = new BorderOdd(drawValue);
        var matrix = new int[height, width];
        var matrix2 = new int[height - 1, width - 1];
        borderOdd.Draw(matrix);
        borderOdd.Draw(matrix2);
        new OutputConsole().Draw(matrix);
        new OutputConsole().Draw(matrix2);
    }
}

```

## Output
`(Width, Height) = (12, 16)`
```
5 5 5 5 5 5 5 5 5 5 5 5 
5 0 0 0 0 0 0 0 0 0 5 5 
5 0 0 0 0 0 0 0 0 0 5 5 
5 0 0 0 0 0 0 0 0 0 5 5 
5 0 0 0 0 0 0 0 0 0 5 5 
5 0 0 0 0 0 0 0 0 0 5 5 
5 0 0 0 0 0 0 0 0 0 5 5 
5 0 0 0 0 0 0 0 0 0 5 5 
5 0 0 0 0 0 0 0 0 0 5 5 
5 0 0 0 0 0 0 0 0 0 5 5 
5 0 0 0 0 0 0 0 0 0 5 5 
5 0 0 0 0 0 0 0 0 0 5 5 
5 0 0 0 0 0 0 0 0 0 5 5 
5 0 0 0 0 0 0 0 0 0 5 5 
5 5 5 5 5 5 5 5 5 5 5 5 
5 5 5 5 5 5 5 5 5 5 5 5 
```
<img width="212" alt="ApiBorderOdd1" src="https://user-images.githubusercontent.com/37650565/71672086-531f1600-2db8-11ea-9f31-ca1f18354816.png">

`(Width, Height) = (11, 15)`
```
5 5 5 5 5 5 5 5 5 5 5 
5 0 0 0 0 0 0 0 0 0 5 
5 0 0 0 0 0 0 0 0 0 5 
5 0 0 0 0 0 0 0 0 0 5 
5 0 0 0 0 0 0 0 0 0 5 
5 0 0 0 0 0 0 0 0 0 5 
5 0 0 0 0 0 0 0 0 0 5 
5 0 0 0 0 0 0 0 0 0 5 
5 0 0 0 0 0 0 0 0 0 5 
5 0 0 0 0 0 0 0 0 0 5 
5 0 0 0 0 0 0 0 0 0 5 
5 0 0 0 0 0 0 0 0 0 5 
5 0 0 0 0 0 0 0 0 0 5 
5 0 0 0 0 0 0 0 0 0 5 
5 5 5 5 5 5 5 5 5 5 5 
```
<img width="261" alt="ApiBorderOdd2" src="https://user-images.githubusercontent.com/37650565/71672090-574b3380-2db8-11ea-91dd-54e5cdeef5fa.png">