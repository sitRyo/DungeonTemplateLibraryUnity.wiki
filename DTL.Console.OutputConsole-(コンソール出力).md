## バージョン 0.1.0以降
**Source >> [DTL.Console.OutputConsole](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Shape.IDrawer-Interface)**

```cs

namespace DTL.Console {
    public class OutputConsole : IDrawer<int> {}
}

```

# 概要
`OutputConsole` とは **"UnityEditorのConsoleにMatrixの内容を描画する"** 機能を持つクラスである。

## インターフェース
[**IDrawer\<int>**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/blob/v2018.1.3/Assets/DungeonTemplateLibrary/Scripts/Shape/DTL.Shape.IDrawer-Interface)

## コンストラクタ
|**Constructors**|**Descriptions**|**Version**|
|---|---|---|
| **OutputConsole()** | Matrixの内容をそのまま出力するOutputConsoleのインスタンスを生成します。 |v0.1.0|
|**OutputConsole(Func<Int32, bool> func, string lhs, string rhs)**|Matrixの各要素に対して, `Func` の条件を満たす場合 `rhs` を、条件を満たさない場合は `lhs` を出力するOutputConsoleのインスタンスを生成します。|v0.1.0|

## メソッド
なし

## インターフェースの実装
|**Name**|**Descriptions**|**Version**|
|---|---|---|
|**[Draw(int32[,])](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/DTL.Shape.IDrawer-Interface.Draw)**|Matrixに描画する|v0.1.0|

## Examples (C#)
```cs
using UnityEngine;
using DTL.Shape;
using DTL.Console;

public class GenerateIsland : MonoBehaviour {
    public int height = 65;
    public int width = 65;

    public int minValue = 10;
    public int altitude = 100;
    public int addAltitude = 50;

    private DiamondSquareAverageCornerIsland diamondSquareAverageCornerIsland;

	void Start() {
        var matrix = new int[height, width];
	    diamondSquareAverageCornerIsland = new DiamondSquareAverageCornerIsland(minValue, altitude, addAltitude);
        diamondSquareAverageCornerIsland.Draw(matrix);

        new OutputConsole().Draw(matrix);
        new OutputConsole(arg => arg < 90, "..", "##").Draw(matrix);
    }	
}
```

## Output
<img width="526" alt="ApiOutputConsole3" src="https://user-images.githubusercontent.com/37650565/71643419-e0049980-2cfc-11ea-90e7-72f1189955b2.png">
<img width="503" alt="ApiOutputConsole2" src="https://user-images.githubusercontent.com/37650565/71643418-e0049980-2cfc-11ea-8851-61a6125e643e.png">
