[Українська](API-UO-Info) · [Русский](RU-API-UO-Info) · [English](EN-API-UO-Info) · [Deutsch](DE-API-UO-Info) · [Français](FR-API-UO-Info) · [Italiano](IT-API-UO-Info) · [Español](ES-API-UO-Info) · [繁體中文](ZH-TW-API-UO-Info) · [日本語](JA-API-UO-Info) · [한국어](KO-API-UO-Info)

# UO.Info

## C# シグネチャ

```csharp
string UO.Info();
string UO.Info(object? serial);
string UO.Info(object? type, object? x, object? y);
string UO.Info(object? type, object? x, object? y, object? z);
```

## 動作と戻り値

Info クエリはデータをスクリプトに返し、ゲーム画面がある場合はフィールド名と値を分けた表も開きます。区切り線、選択、Ctrl+C、スクロールに対応します。画面がない場合は GUI を作成しません。クライアントが把握する情報のみ取得でき、サーバーの非公開状態は取得できません。

Info はアイテムやキャラクター、InfoTile は地形や静的オブジェクト、InfoGump は指定サーバー画面、InfoGumps は有効なサーバー画面一覧を調べます。Info と InfoTile の引数なし形式は画面でターゲットを要求します。画面なしでは serial や座標を指定してください。引数なしの戻り値は選択案内です。

## 引数

- `serial` — オブジェクトのシリアル番号または保存済み別名。
- `type` — アイテムの画像 ID。-1 は指定位置のすべての種類に一致。
- `x` — ワールドの X 座標。
- `y` — ワールドの Y 座標。
- `z` — Z 高度。短い形式では 0。

プレフィックスは C# Scripts IDE で設定し、# は例です。引数は空白区切りで、引用符内の文字列は一つの引数です。id は serial、type は graphic です。xy x y [z] は位置にある最初の読み込み済み対象、type のみは最初の一致対象です。InfoTile(x,y,map) の第3引数は Z ではなくマップです。

## チャットコマンド

```text
#info
#UO.Info id 0x40001234
#info type 0x0EED
#info xy 1450 1690
#info type 0x0EED xy 1450 1690 0
```

## 完全な C# の例

各コードブロックは独立した完全な .csx です。例の serial、type、座標を置き換えてください。引数順序と C# の名前付き引数はシグネチャに従います。

### 1

```csharp
string report = UO.Info(0x40001234);
UO.Print(report);
```

### 2

```csharp
string InspectSelf() => UO.Info("self");
UO.Print(InspectSelf());
```

### 3

```csharp
foreach (int serial in new[] { 0x40001234, 0x40005678 })
{
    string report = UO.Info(serial);
    UO.Print(report);
}
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        string report = api.Info(0x40001234);
        api.Print(report);
    }
}
```

## 内部呼び出し

```text
CSharpGameApi.Info
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.Info
```

```text
ClassicUOInjectionApiBridge -> YokoInfoReport -> YokoInfoGump
```
