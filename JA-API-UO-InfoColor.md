[Українська](API-UO-InfoColor) · [Русский](RU-API-UO-InfoColor) · [English](EN-API-UO-InfoColor) · [Deutsch](DE-API-UO-InfoColor) · [Français](FR-API-UO-InfoColor) · [Italiano](IT-API-UO-InfoColor) · [Español](ES-API-UO-InfoColor) · [繁體中文](ZH-TW-API-UO-InfoColor) · [日本語](JA-API-UO-InfoColor) · [한국어](KO-API-UO-InfoColor)

# UO.InfoColor

## C# シグネチャ

```csharp
string UO.InfoColor();
string UO.InfoColor(object? serial);
```

## 動作と戻り値

呼び出し元によって表示が変わります。ゲーム内チャットのコマンドは、項目、値、Ctrl+C、スクロールを備えた表を開きます。通常の C# スクリプトは、ゲーム画面が開いていても、ウィンドウやターゲットなしで文字列を受け取ります。取得できるのはクライアントが知る情報です。

引数なしの Info と InfoTile は、画面内チャットではターゲットを開始します。スクリプトの Info() は最後の物件ターゲットまたは自分を、InfoTile() は足元の地形を読みます。serial、type、座標で対象を指定できます。InfoTile(x,y,map) の第3引数はマップ番号です。

## 引数

- `serial` — オブジェクトのシリアル番号または保存済み別名。

プレフィックスは C# Scripts IDE で設定し、# は例です。引数は空白区切りで、引用符内の文字列は一つの引数です。id は serial、type は graphic です。xy x y [z] は位置にある最初の読み込み済み対象、type のみは最初の一致対象です。InfoTile(x,y,map) の第3引数は Z ではなくマップです。

## チャットコマンド

```text
#infocolor 0x40001234
```

## 完全な C# の例

各コードブロックは独立した完全な .csx です。例の serial、type、座標を置き換えてください。引数順序と C# の名前付き引数はシグネチャに従います。

### 1

```csharp
UO.Print(UO.InfoColor(0x40001234));
```

### 2

```csharp
string report = UO.InfoColor();
UO.Print(report);
```

### 3

```csharp
foreach (int serial in new[] { 0x40001234, 0x40005678 })
    UO.Print(UO.InfoColor(serial));
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        api.Print(api.InfoColor(0x40001234));
    }
}
```

## 内部呼び出し

```text
CSharpGameApi.InfoColor
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.InfoColor
```

```text
ClassicUOInjectionApiBridge -> BadNewbieInfoReport -> BadNewbieInfoGump
```
