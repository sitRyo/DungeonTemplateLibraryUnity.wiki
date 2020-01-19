# How to install
## Introduction
DungeonTemplateLibararyUnity(DTLUnity)とは, [DungeonTemplateLibrary](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki)をUnityでも使えるように移植したオープンソースのスクリプト型地形・ダンジョン生成アセットです。

## Prerequisites
* 対応バージョン : unity2018.1.3以降

## Install DTLUnity
1. [Release](https://github.com/sitRyo/DungeonTemplateLibraryUnity/releases)から最新のUnityPackageをダウンロード。
2. DTLUnityをインストールするUnityプロジェクトを起動。
3. ダウンロードしたUnityPackageを起動。

<div align="center">
<img src="https://user-images.githubusercontent.com/37650565/72684648-d7e29180-3b25-11ea-941a-9d970d070244.png">
</div>

4. UnityPackageをインポート。
<br><br>
<div align="center">
<img src="https://user-images.githubusercontent.com/37650565/72684704-4a537180-3b26-11ea-9ce4-35a374c49c11.png">
</div>
<br><br>

## Configure Setting
**error CS1644: Feature `expression bodied members' cannot be used because it is not part of the C# 4.0 language specification**のエラーが発生した場合。
1. Edit → Project Setting → Playerを選択。
<br><br>
<div align="center">
<img src="https://user-images.githubusercontent.com/37650565/72684780-e1b8c480-3b26-11ea-8629-479d6f3d1068.png">
</div>
<br><br>
2. Other Settings → Configuration 内の Scripting Runtime Versionを.NET 4.X Equivalentに変更。
<br><br>
<div align="center">
<img src="https://user-images.githubusercontent.com/37650565/72684999-f26a3a00-3b28-11ea-9a1e-54f728876bd5.png">
</div>
<br><br>

## Demo
UnityPackageには[API List](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/API-reference-list)で紹介している形状生成クラスのDemo Sceneが入っています。

こちらはPerlinNoiseクラスの初期デモです。UnityのPlayボタンを押す度に異なる地形が生成されます。
<br><br>
![demo1](https://user-images.githubusercontent.com/37650565/72684896-cb5f3880-3b27-11ea-8768-cd1f07ee70bd.png)

テクスチャやスカイボックス, 生成された地形, パラメータを編集して自分好みの地形を作ってみてください！！
<br><br>
![コメント 2019-11-03 193644](https://user-images.githubusercontent.com/37650565/72233454-d3d8e000-360a-11ea-8ac0-79af0fbb9168.png)
<br><br>
![コメント 2019-10-31 160823](https://user-images.githubusercontent.com/37650565/72233453-d3d8e000-360a-11ea-8bb9-cf1ffcf79e48.png)