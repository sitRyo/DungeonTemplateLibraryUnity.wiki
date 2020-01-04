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
[**DTL.Base.RectBaseRogueLike\<TDerived>**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.RectBaseRogueLike) → **DTL.Shape.RogueLike**

## インターフェース
[**IDrawer\<int>**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Shape.IDrawer-Interface)

## コンストラクタ
```cs
// (1)
public RogueLike();
// (2)
public RogueLike(uint startX, uint startY, uint width, uint height)
// (3)
public RogueLike(RogueLikeList drawValue)
// (4)
public RogueLike(RogueLikeList drawValue, uint maxWay)
// (5)
public RogueLike(RogueLikeList drawValue, uint maxWay, [DTL.Base.Coordinate2DimensionalAndLength2DimensionalmatrixRange](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Base.Coordinate2DimensionalAndLength2DimensionalmatrixRange) roomRange)
// (6)
public RogueLike(RogueLikeList drawValue, uint maxWay, [DTL.Base.Coordinate2DimensionalAndLength2DimensionalmatrixRange](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Base.Coordinate2DimensionalAndLength2DimensionalmatrixRange) roomRange, [DTL.Base.Coordinate2DimensionalAndLength2DimensionalmatrixRange](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Base.Coordinate2DimensionalAndLength2DimensionalmatrixRange) wayRange)
// (7)
public RogueLike(int outsideWallId, int insideWallId, int roomId, int entranceId, int wayId)
// (8)
public RogueLike(int outsideWallId, int insideWallId, int roomId, int entranceId, int wayId, uint maxWay)
// (9)
public RogueLike(int outsideWallId, int insideWallId, int roomId, int entranceId, int wayId, uint maxWay,
            [DTL.Base.Coordinate2DimensionalAndLength2DimensionalmatrixRange](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Base.Coordinate2DimensionalAndLength2DimensionalmatrixRange) roomRange)
// (10)
public RogueLike(int outsideWallId, int insideWallId, int roomId, int entranceId, int wayId, uint maxWay,
            [DTL.Base.Coordinate2DimensionalAndLength2DimensionalmatrixRange](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Base.Coordinate2DimensionalAndLength2DimensionalmatrixRange) roomRange, [DTL.Base.Coordinate2DimensionalAndLength2DimensionalmatrixRange](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Base.Coordinate2DimensionalAndLength2DimensionalmatrixRange) wayRange)
// (11)
public RogueLike([DTL.Base.Coordinate2DimensionalAndLength2DimensionalmatrixRange](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Base.Coordinate2DimensionalAndLength2DimensionalmatrixRange) matrixRange, RogueLikeList drawValue, uint maxWay)
// (12)
public RogueLike([DTL.Base.Coordinate2DimensionalAndLength2DimensionalmatrixRange](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Base.Coordinate2DimensionalAndLength2DimensionalmatrixRange) matrixRange, RogueLikeList drawValue, uint maxWay, [DTL.Base.Coordinate2DimensionalAndLength2DimensionalmatrixRange](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Base.Coordinate2DimensionalAndLength2DimensionalmatrixRange) roomRange)
// (13)
public RogueLike([DTL.Base.Coordinate2DimensionalAndLength2DimensionalmatrixRange](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Base.Coordinate2DimensionalAndLength2DimensionalmatrixRange) matrixRange, RogueLikeList drawValue, uint maxWay,     [DTL.Base.Coordinate2DimensionalAndLength2DimensionalmatrixRange](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Base.Coordinate2DimensionalAndLength2DimensionalmatrixRange) roomRange, [DTL.Base.Coordinate2DimensionalAndLength2DimensionalmatrixRange](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Base.Coordinate2DimensionalAndLength2DimensionalmatrixRange) wayRange)
// (14)
public RogueLike(uint startX, uint startY, uint width, uint height, RogueLikeList drawValue,
            uint maxWay)
// (15)            
public RogueLike(uint startX, uint startY, uint width, uint height, RogueLikeList drawValue,
            uint maxWay, [DTL.Base.Coordinate2DimensionalAndLength2DimensionalmatrixRange](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Base.Coordinate2DimensionalAndLength2DimensionalmatrixRange) roomRange)
// (16)
public RogueLike(uint startX, uint startY, uint width, uint height, RogueLikeList drawValue,
            uint maxWay, [DTL.Base.Coordinate2DimensionalAndLength2DimensionalmatrixRange](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Base.Coordinate2DimensionalAndLength2DimensionalmatrixRange) roomRange, [DTL.Base.Coordinate2DimensionalAndLength2DimensionalmatrixRange](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Base.Coordinate2DimensionalAndLength2DimensionalmatrixRange) wayRange)
// (17)
public RogueLike([DTL.Base.Coordinate2DimensionalAndLength2DimensionalmatrixRange](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Base.Coordinate2DimensionalAndLength2DimensionalmatrixRange) matrixRange)         
```



## プロパティ
|**Name**|**Descriptions**|**Version**|
|---|---|---|
|**int outsideWall**|外壁の値|v0.1.0|
|**int wall**|外壁の値|v0.1.0|
|**int insideWall**|内壁の値|v0.1.0|
|**int room**|部屋の値|v0.1.0|
|**int entrance**|エントランスの値|v0.1.0|
|**int way**|道の値|v0.1.0|
|**uint startX**|描画の開始点X|v0.1.0|
|**uint startY**|描画の開始点Y|v0.1.0|
|**uint width**|描画横幅W|v0.1.0|
|**uint height**|描画縦幅H|v0.1.0|

## メソッド### **描画範囲取得/描画値取得**
|**Name**|**Descriptions**|**Version**|
|---|---|---|
|[**GetPointX**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.GetPointX)|描画始点座標Xを取得|v0.1.0|
|[**GetPointY**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.GetPointY)|描画始点座標Yを取得|v0.1.0|
|[**GetWidth**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.GetWidth)|描画横幅Wを取得|v0.1.0|
|[**GetHeight**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.Getheight)|描画縦幅Hを取得|v0.1.0|
|[**GetValue**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.RectBaseRogueLike.GetValue)|描画値を取得|v0.1.0|
|[**GetOutsideWall**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.RectBaseRogueLike.GetOutsideWall)|外壁の値を取得|v0.1.0|
|[**GetWall**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.RectBaseRogueLike.GetWall)|外壁の値を取得|v0.1.0|
|[**GetInsideWall**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.RectBaseRogueLike.GetInsideWall)|内壁の値を取得|v0.1.0|
|[**GetRoom**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.RectBaseRogueLike.GetRoom)|部屋の値を取得|v0.1.0
|[**GetEntrance**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.RectBaseRogueLike.GetEntrance)|エントランスの値を取得|v0.1.0|
|[**GetWay**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.RectBaseRogueLike.GetWay)|道の値を取得|v0.1.0|

### 描画範囲指定/描画値指定

|**Name**|**Descriptions**|**Version**|
|:---|:---|:---|
|[**SetPointX**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.SetPointX)|描画始点座標Xを指定|v0.1.0|
|[**SetPointY**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.SetPointY)|描画始点座標Yを指定|v0.1.0|
|[**SetWidth**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.SetPointW)|描画横幅Wを指定|v0.1.0|
|[**SetHeight**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.SetPointH)|描画縦幅Hを指定|v0.1.0|
|[**SetPoint**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.SetPointW)|描画始点座標(X,Y)を指定|v0.1.0|
|[**SetRange**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.SetRange)|描画範囲(X,Y,W,H)を指定|v0.1.0|
|[**SetValue**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.RectBaseRogueLike.SetValue)|描画値を指定|v0.1.0|
|[**SetOutsideWall**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.RectBaseRogueLike.SetOutsideWall)|外壁の値を指定|v0.1.0|
|[**SetWall**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.RectBaseRogueLike.SetWall)|外壁の値を指定|v0.1.0|
|[**SetInsideWall**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.RectBaseRogueLike.SetInsideWall)|内壁の値を設定|v0.1.0|
|[**SetRoom**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.RectBaseRogueLike.SetRoom)|部屋の値を設定|v0.1.0
|[**SetEntrance**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.RectBaseRogueLike.SetEntrance)|エントランスの値を設定|v0.1.0|
|[**SetWay**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.RectBaseRogueLike.SetWay)|道の値を設定|v0.1.0|

### 描画範囲消去/描画値消去

|名前|説明|対応バージョン|
|:---|:---|:---|
|[**ClearPointX**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.ClearPointX)|描画始点座標Xを消去|v0.1.0|
|[**ClearPointY**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.ClearPointY)|描画始点座標Yを消去|v0.1.0|
|[**ClearWidth**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.ClearWidth)|描画横幅Wを消去|v0.1.0|
|[**ClearHeight**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.ClearHeight)|描画縦幅Hを消去|v0.1.0|
|[**ClearPoint**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.ClearPoint)|描画始点座標(X,Y)を消去|v0.1.0|
|[**ClearRange**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.BasicRect.ClearRange)|描画範囲(X,Y,W,H)を消去|v0.1.0|
|[**ClearValue**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.RectBaseRogueLike.ClearValue)|描画値を消去|v0.1.0|
|[**Clear**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.RectBaseRogueLike.Clear)|描画範囲と描画値を消去|v0.1.0|
|[**ClearOutsideWall**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.RectBaseRogueLike.ClearOutsideWall)|外壁の値を消去|v0.1.0|
|[**ClearWall**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.RectBaseRogueLike.ClearWall)|外壁の値を消去|v0.1.0|
|[**ClearInsideWall**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.RectBaseRogueLike.ClearInsideWall)|内壁の値を消去|v0.1.0|
|[**ClearRoom**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.RectBaseRogueLike.ClearRoom)|部屋の値を消去|v0.1.0
|[**ClearEntrance**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.RectBaseRogueLike.ClearEntrance)|エントランスの値を消去|v0.1.0|
|[**ClearWay**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.RectBaseRogueLike.ClearWay)|道の値を消去|v0.1.0|

## インターフェースの実装
|**Name**|**Descriptions**|**Version**|
|---|---|---|
|**[Draw(int[,])](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Shape.IDrawer-Interface.Draw)**|Matrixに描画する|v0.1.0|
|**[Create(int[,])](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Shape.IDrawer-Interface.Create)**|Matrixに描画してMatrixを返す|v0.1.0|

## Examples (C#)
```cs
using MatrixRange = DTL.Base.Coordinate2DimensionalAndLength2DimensionalmatrixRange;

public class GenerateRogueLikeDungeon : MonoBehaviour {
    private readonly int height = 32;
    private readonly int width = 48;
    private const int outsideWallId = 0;
    private const int insideWallId = 1;
    private const int roomId = 2;
    private const int entranceId = 3;
    private const int wayId = 4;

    public GameObject OutsideWall;
    public GameObject InsideWall;
    public GameObject Room;
    public GameObject Entrance;
    public GameObject Way;

    RogueLike rogueLike = new RogueLike(0, 1, 2, 3, 4, 30,
        new MatrixRange(3, 3, 2, 2), new MatrixRange(3, 3, 4, 4));

    void Start() {
        int[,] matrix = new int[height, width];
        rogueLike.Draw(matrix);
        new OutputConsole().Draw(matrix);
        DungeonInstantiate(matrix, height, width);
    }

    private void DungeonInstantiate(int[,] matrix, int h, int w) {
        for (int i = 0; i < h; ++i) {
            for (int j = 0; j < w; ++j) {
                int pos1 = j;
                switch (matrix[i, j]) {
                    case outsideWallId:
                        Instantiate(OutsideWall, new Vector3(pos1, 0, i), Quaternion.identity);
                        break;
                    case insideWallId:
                        Instantiate(InsideWall, new Vector3(pos1, 0, i), Quaternion.identity);
                        break;
                    case roomId:
                        Instantiate(Room, new Vector3(pos1, 0, i), Quaternion.identity);
                        break;
                    case entranceId:
                        Instantiate(Entrance, new Vector3(pos1, 0, i), Quaternion.identity);
                        break;
                    case wayId:
                        Instantiate(Way, new Vector3(pos1, 0, i), Quaternion.identity);
                        break;
                }
            }
        }
    }
}
```

## Output
[![Unity](https://github.com/Kasugaccho/DungeonPicture/blob/master/Picture/Unity/Screenshot/rl540.gif)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/API-reference)

[![Unity](https://github.com/Kasugaccho/DungeonPicture/blob/master/Picture/Unity/Screenshot/rl270_ch.gif)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/API-reference)
