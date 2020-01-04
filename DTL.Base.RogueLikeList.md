## バージョン 0.1.0以降
```cs
DTL.Base {
    public class RogueLikeList
}
```

# 概要
`RogueLikeList` は **"ローグライクダンジョンに使用する基本的な情報を持つクラス"** である。

## コンストラクタ
```cs
public RogueLikeList()
public RogueLikeList(int wallId, int wayId)
public RogueLikeList(int wallId, int roomId, int wayId)
public RogueLikeList(int wallId, int roomId, int entranceId, int wayId)
public RogueLikeList(int outsideWallId, int insideWallId, int roomId, int entranceId, int wayId) 
```

引数はそれぞれプロパティに割り当てられる。<br>
設定しない場合, 対応するプロパティには整数値の`0`が割り当てられる。

## プロパティ
|**Name**|**Descriptions**|**Version**|
|---|---|---|
|**int outsideWallId**|外壁|v0.1.0|
|**int insideWallId**|内壁|v0.1.0|
|**int roomId**|部屋|v0.1.0|
|**int entranceId**|エントランス|v0.1.0|
|**int wayId**|道|v0.1.0|

## メソッド
なし
