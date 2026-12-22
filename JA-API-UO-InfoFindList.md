[Українська](API-UO-InfoFindList) · [Русский](RU-API-UO-InfoFindList) · [English](EN-API-UO-InfoFindList) · [Deutsch](DE-API-UO-InfoFindList) · [Français](FR-API-UO-InfoFindList) · [Italiano](IT-API-UO-InfoFindList) · [Español](ES-API-UO-InfoFindList) · [繁體中文](ZH-TW-API-UO-InfoFindList) · [日本語](JA-API-UO-InfoFindList) · [한국어](KO-API-UO-InfoFindList)

# UO.InfoFindList

[エントリーポイントの実装](JA-Runtime-Entry-Points#entry-uo-infofindlist)

## C# シグネチャ

```csharp
string UO.InfoFindList();
```

## 動作と戻り値

呼び出し元によって表示が変わります。ゲーム内チャットのコマンドは、項目、値、Ctrl+C、スクロールを備えた表を開きます。通常の C# スクリプトは、ゲーム画面が開いていても、ウィンドウやターゲットなしで文字列を受け取ります。取得できるのはクライアントが知る情報です。

引数なしの Info と InfoTile は、画面内チャットではターゲットを開始します。スクリプトの Info() は最後の物件ターゲットまたは自分を、InfoTile() は足元の地形を読みます。serial、type、座標で対象を指定できます。InfoTile(x,y,map) の第3引数はマップ番号です。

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
ClassicUOInjectionApiBridge -> BadNewbieInfoReport -> BadNewbieInfoGump
```
