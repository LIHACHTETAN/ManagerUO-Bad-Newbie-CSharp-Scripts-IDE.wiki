[Українська](API-UO-InfoGumps) · [Русский](RU-API-UO-InfoGumps) · [English](EN-API-UO-InfoGumps) · [Deutsch](DE-API-UO-InfoGumps) · [Français](FR-API-UO-InfoGumps) · [Italiano](IT-API-UO-InfoGumps) · [Español](ES-API-UO-InfoGumps) · [繁體中文](ZH-TW-API-UO-InfoGumps) · [日本語](JA-API-UO-InfoGumps) · [한국어](KO-API-UO-InfoGumps)

# UO.InfoGumps

## C# シグネチャ

```csharp
string UO.InfoGumps();
string UO.InfoGumps(object? gump);
```

## 動作と戻り値

Info クエリはデータをスクリプトに返し、ゲーム画面がある場合はフィールド名と値を分けた表も開きます。区切り線、選択、Ctrl+C、スクロールに対応します。画面がない場合は GUI を作成しません。クライアントが把握する情報のみ取得でき、サーバーの非公開状態は取得できません。

InfoGump() および InfoGump last / Info Gump Last Gump は最後の有効なサーバー画面を読みます。明示 ID は指定画面を選びます。情報画面自体は最後のサーバー gump を置き換えません。InfoGumps は一覧を返し、画面がある場合に表を開きます。

## 引数

- `gump` — サーバーウィンドウ ID またはインデックス。-1 は最後のアクティブなもの。

プレフィックスは C# Scripts IDE で設定し、# は例です。引数は空白区切りで、引用符内の文字列は一つの引数です。id は serial、type は graphic です。xy x y [z] は位置にある最初の読み込み済み対象、type のみは最初の一致対象です。InfoTile(x,y,map) の第3引数は Z ではなくマップです。

## チャットコマンド

```text
#infogumps
```

## 完全な C# の例

各コードブロックは独立した完全な .csx です。例の serial、type、座標を置き換えてください。引数順序と C# の名前付き引数はシグネチャに従います。

### 1

```csharp
UO.Print(UO.InfoGumps());
```

### 2

```csharp
string report = UO.InfoGumps(0x12345678);
UO.Print(report);
```

### 3

```csharp
string ReadAllWindows() => UO.InfoGumps();
UO.Print(ReadAllWindows());
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        api.Print(api.InfoGumps());
    }
}
```

## 内部呼び出し

```text
CSharpGameApi.InfoGumps
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.InfoGumps
```

```text
ClassicUOInjectionApiBridge -> YokoInfoReport -> YokoInfoGump
```
