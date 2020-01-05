## バージョン 0.1.0以降
```cs
namespace DTL.Shape {
    public class SimpleRogueLike
}
```

# 概要
`SimpleRogueLike`とは **"部屋の数, 部屋の大きさ, ランダム値を指定することでシンプルなローグライクダンジョンを生成する"** 機能を持つクラスである。

## 継承
[**DTL.Range.RectBaseSimpleRogueLike\<TDerived>**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Range.RectBaseSimpleRogueLike) → SiimpleRogueLike

## インターフェース
[**IDrawer\<int>**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Shape.IDrawer-Interface)

## コンストラクタ
```cs
// (1)
SimpleRogueLike()
// (2)
SimpleRogueLike(int roomVaue)
// (3)
SimpleRogueLike(int roomValue, int roadValue) 
// (4)
SimpleRogueLike(int roomValue, int roadValue, uint divisionMin, uint divisionRandMax, uint roomMinX, uint roomRandMaxX, uint roomMinY, uint roomRandMaxY)
// (5)
SimpleRogueLike(DTL.Base.Coordinate2DimensionalAndLength2DimensionalmatrixRange matrixRange)
// (6)
SimpleRogueLike(DTL.Base.Coordinate2DimensionalAndLength2DimensionalmatrixRange matrixRange, int roomVaue)
// (7)
SimpleRogueLike(DTL.Base.Coordinate2DimensionalAndLength2DimensionalmatrixRange matrixRange, int roomValue, int roadValue) 
// (8)
SimpleRogueLike(DTL.Base.Coordinate2DimensionalAndLength2DimensionalmatrixRange matrixRange, int roomValue, int roadValue, uint divisionMin, uint divisionRandMax, uint roomMinX, uint roomRandMaxX, uint roomMinY, uint roomRandMaxY)
```
|**説明**|
|---|
|(1) 空のSimpleRogueLikeのインスタンスを生成する。|
|(2), (3) 描画値を指定したSimpleRogueLikeのインスタンスを生成する。|
|(4) 描画値と部屋の数, 部屋の数の幅, 部屋の大きさの最小XY, 部屋の大きさの幅XYを指定したSimpleRogueLikeのインスタンスを生成する。|
|(5) ~ (8) それぞれ描画範囲が追加されたコンストラクタ。|

## プロパティ
|**Name**|**Descriptions**|**Version**|
|---|---|---|
|**double probabilityValue**|landValueの生成確率|v0.1.0|
|**int landValue**|True時の値|v0.1.0|
|**int seaValue**|Flase時の値|v0.1.0|

## メソッド
### **描画範囲取得/描画値取得**
|**Name**|**Descriptions**|**Version**|
|---|---|---|
|**GetPointX**|描画始点座標Xを取得|v0.1.0|
|**GetPointY**|描画始点座標Yを取得|v0.1.0|
|**GetWidth**|描画横幅Wを取得|v0.1.0|
|**GetHeight**|描画縦幅Hを取得|v0.1.0|
|**GetValue**|描画値を取得|v0.1.0|

### 描画範囲指定/描画値指定

|**Name**|**Descriptions**|**Version**|
|:---|:---|:---|
|**SetPointX**|描画始点座標Xを指定|v0.1.0|
|**SetPointY**|描画始点座標Yを指定|v0.1.0|
|**SetWidth**|描画横幅Wを指定|v0.1.0|
|**SetHeight**|描画縦幅Hを指定|v0.1.0|
|**SetPoint**|描画始点座標(X,Y)を指定|v0.1.0|
|**SetRange**|描画範囲(X,Y,W,H)を指定|v0.1.0|
|**SetValue**|描画値を指定|v0.1.0|

### 描画範囲消去/描画値消去

|名前|説明|対応バージョン|
|:---|:---|:---|
|**ClearPointX**|描画始点座標Xを消去|v0.1.0|
|**ClearPointY**|描画始点座標Yを消去|v0.1.0|
|**ClearWidth**|描画横幅Wを消去|v0.1.0|
|**ClearHeight**|描画縦幅Hを消去|v0.1.0|
|**ClearPoint**|描画始点座標(X,Y)を消去|v0.1.0|
|**ClearRange**|描画範囲(X,Y,W,H)を消去|v0.1.0|
|**ClearValue**|描画値を消去|v0.1.0|
|**Clear**|描画範囲と描画値を消去|v0.1.0|

## インターフェースの実装
|**Name**|**Descriptions**|**Version**|
|---|---|---|
|**[Draw(int[,])](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Shape.IDrawer-Interface.Draw)**|Matrixに描画する|v0.1.0|
|**[Create(int[,])](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Shape.IDrawer-Interface.Create)**|Matrixに描画してMatrixを返す|v0.1.0|

## Examples (C#)
```cs

using DTL.Console;
using UnityEngine;
using DTL.Shape;
using RangeMatrix = DTL.Base.Coordinate2DimensionalAndLength2Dimensional;

public class GenerateSimpleRogueLikeDungeon : MonoBehaviour {

    public int width = 48;
    public int height = 36;
    public uint divisionMin = 4;
    public uint divisionRandMax = 4;
    public uint roomMinX = 5;
    public uint roomRandMaxX = 2;
    public uint roomMinY = 5;
    public uint roomRandMaxY = 2;

    private SimpleRogueLike simpleRogueLike;
    public GameObject Floor;
    public GameObject Wall;

    private void Start() {
        int[,] matrix = new int[height, width];
        simpleRogueLike 
            = new SimpleRogueLike(1, 2, divisionMin, divisionRandMax, roomMinX, roomRandMaxX, roomMinY, roomRandMaxY);
        simpleRogueLike.Draw(matrix);
        new OutputConsole().Draw(matrix);
        DungeonInstantiate(matrix);
    }

    private void DungeonInstantiate(int[,] matrix) {
        for (int i = 0; i < height; ++i) {
            for (int j = 0; j < width; ++j) {
                if (matrix[i, j] == 0) {
                    Instantiate(Wall, new Vector3(j, 0, i), Quaternion.identity);
                } else {
                    Instantiate(Floor, new Vector3(j, 0, i), Quaternion.identity);
                }
            }
        }
    }
}

```

## Output
