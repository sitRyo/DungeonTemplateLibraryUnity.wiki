## バージョン 0.1.0以降
```cs
namespace DTL.Shape {
    public class RogueLike
}
```

# 概要
`RogueLike`とは **"Matrixの描画範囲に"** 機能を持つクラスである。

描画範囲の全てを必ず塗りつぶすとは限らない **(Matrixの初期化が必要)**

## 継承
[**DTL.Base.RectBaseWithValue\<TDerived>**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.RectBaseWithValue) → **DTL.Shape.AscendingOrder**

## インターフェース
[**IDrawer\<int>**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Shape.IDrawer-Interface)

## コンストラクタ
```cs
public RogueLike();


public RogueLike(MatrixRange matrixRange);

        public RogueLike(uint startX, uint startY, uint width, uint height) : base(startX, startY, width, height) {
        }

        public RogueLike(RogueLikeList drawValue) : base(drawValue) {
        }

        public RogueLike(RogueLikeList drawValue, uint maxWay) : base(drawValue, maxWay) {
        }

        public RogueLike(RogueLikeList drawValue, uint maxWay, MatrixRange roomRange) : base(drawValue, maxWay,
            roomRange) {
        }

        public RogueLike(RogueLikeList drawValue, uint maxWay, MatrixRange roomRange, MatrixRange wayRange) : base(
            drawValue, maxWay, roomRange, wayRange) {
        }

        public RogueLike(int outsideWallId, int insideWallId, int roomId, int entranceId, int wayId) : base(
            outsideWallId, insideWallId, roomId, entranceId, wayId) {
        }

        public RogueLike(int outsideWallId, int insideWallId, int roomId, int entranceId, int wayId, uint maxWay) :
            base(outsideWallId, insideWallId, roomId, entranceId, wayId, maxWay) {
        }

        public RogueLike(int outsideWallId, int insideWallId, int roomId, int entranceId, int wayId, uint maxWay,
            MatrixRange roomRange) : base(outsideWallId, insideWallId, roomId, entranceId, wayId, maxWay, roomRange) {
        }

        public RogueLike(int outsideWallId, int insideWallId, int roomId, int entranceId, int wayId, uint maxWay,
            MatrixRange roomRange, MatrixRange wayRange) : base(outsideWallId, insideWallId, roomId, entranceId, wayId,
            maxWay,
            roomRange, wayRange) {
        }

        public RogueLike(MatrixRange matrixRange, RogueLikeList drawValue, uint maxWay) : base(matrixRange, drawValue,
            maxWay) {
        }

        public RogueLike(MatrixRange matrixRange, RogueLikeList drawValue, uint maxWay, MatrixRange roomRange) : base(
            matrixRange, drawValue, maxWay, roomRange) {
        }

        public RogueLike(MatrixRange matrixRange, RogueLikeList drawValue, uint maxWay, MatrixRange roomRange,
            MatrixRange wayRange) : base(matrixRange, drawValue, maxWay, roomRange, wayRange) {
        }

        public RogueLike(uint startX, uint startY, uint width, uint height, RogueLikeList drawValue,
            uint maxWay) : base(startX, startY, width, height, drawValue, maxWay) {
        }

        public RogueLike(uint startX, uint startY, uint width, uint height, RogueLikeList drawValue,
            uint maxWay, MatrixRange roomRange) : base(startX, startY, width, height, drawValue, maxWay, roomRange) {
        }

        public RogueLike(uint startX, uint startY, uint width, uint height, RogueLikeList drawValue,
            uint maxWay, MatrixRange roomRange, MatrixRange wayRange) : base(startX, startY, width, height, drawValue,
            maxWay, roomRange, wayRange) {
        }
    }
```

## プロパティ
|**Name**|**Descriptions**|**Version**|
|---|---|---|
|**[DrawValue](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.RectBaseWithValue.DrawValue)**|Matrixに描画する値|v0.1.0|
|**uint startX**|描画の開始点X|v0.1.0|
|**uint startY**|描画の開始点Y|v0.1.0|
|**uint width**|描画横幅W|v0.1.0|
|**uint height**|描画縦幅H|v0.1.0|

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
|[**SetWidth**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.SetPointW)|描画横幅Wを指定|v0.1.0|
|[**SetHeight**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.SetPointH)|描画縦幅Hを指定|v0.1.0|
|[**SetPoint**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.SetPointW)|描画始点座標(X,Y)を指定|v0.1.0|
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