[Українська](API-UO-InfoFindList) · [Русский](RU-API-UO-InfoFindList) · [English](EN-API-UO-InfoFindList) · [Deutsch](DE-API-UO-InfoFindList) · [Français](FR-API-UO-InfoFindList) · [Italiano](IT-API-UO-InfoFindList) · [Español](ES-API-UO-InfoFindList) · [繁體中文](ZH-TW-API-UO-InfoFindList) · [日本語](JA-API-UO-InfoFindList) · [한국어](KO-API-UO-InfoFindList)

# UO.InfoFindList

## C# シグネチャ

```csharp
string UO.InfoFindList();
```

## 動作と戻り値

Info クエリはデータをスクリプトに返し、ゲーム画面がある場合はフィールド名と値を分けた表も開きます。区切り線、選択、Ctrl+C、スクロールに対応します。画面がない場合は GUI を作成しません。クライアントが把握する情報のみ取得でき、サーバーの非公開状態は取得できません。

Info はアイテムやキャラクター、InfoTile は地形や静的オブジェクト、InfoGump は指定サーバー画面、InfoGumps は有効なサーバー画面一覧を調べます。Info と InfoTile の引数なし形式は画面でターゲットを要求します。画面なしでは serial や座標を指定してください。引数なしの戻り値は選択案内です。

## 引数

引数はありません。

プレフィックスは C# Scripts IDE で設定し、# は例です。引数は空白区切りで、引用符内の文字列は一つの引数です。id は serial、type は graphic です。xy x y [z] は位置にある最初の読み込み済み対象、type のみは最初の一致対象です。InfoTile(x,y,map) の第3引数は Z ではなくマップです。

## チャットコマンド

```text
#infofindlist
```

## 完全な C# の例

各コードブロックは独立した完全な .csx です。例の serial、type、座標を置き換えてください。引数順序と C# の名前付き引数はシグネチャに従います。

### 1

```csharp
UO.Print(UO.InfoFindList());
```

### 2

```csharp
string ReadDefinitions() => UO.InfoFindList();
UO.Print(ReadDefinitions());
```

### 3

```csharp
string report = UO.InfoFindList();
foreach (string line in report.Split('\n'))
    UO.Print(line);
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        api.Print(api.InfoFindList());
    }
}
```

## 内部呼び出し

```text
CSharpGameApi.InfoFindList
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.InfoFindList
```

```text
ClassicUOInjectionApiBridge -> YokoInfoReport -> YokoInfoGump
```
