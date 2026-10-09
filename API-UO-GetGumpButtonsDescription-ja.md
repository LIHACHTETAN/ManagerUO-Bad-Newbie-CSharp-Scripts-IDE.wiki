# UO.GetGumpButtonsDescription

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

通常のサーバーのガンプ ボタンの説明を返します。

## 正確な構文

```text
UO.GetGumpButtonsDescription(GumpIndex:Any) -> Array
```

## パラメーター

- `GumpIndex` — 必須 Integer は、0 から GetGumpsCount()-1 までのアクティブ サーバー ガンプのインデックスです。これはGumpID/serialではありません。リスト外の負の数値とインデックスは無効です。ウィンドウを開いたり、閉じたり、並べ替えたりすると、インデックスが変更される可能性があります。続行する前に、GetGumpID/GetGumpSerial を確認してください。

## 戻り値

Array<String> - 通常のボタンの説明。 [] - インデックスが無効であるか、一致する要素がありません。行インデックスは 0 で始まります。 ID コントロールではありません。

## 動作

- アクティブなサーバーガンプで動作します。バックパック、マップ、設定、その他のローカル ウィンドウはこのリストには含まれません。 1 回の呼び出しでゲーム スレッド内のデータを読み取ります。呼び出しが異なれば、リストの異なる状態が表示される場合があります。
- 各行には、ButtonID、action、toPage およびグラフィックスが含まれます。ラジオ ボタンは通常の回答ボタンではありません。
- SilentMode=0 の場合、空でない結果もテキスト ウィンドウに追加され、テキスト ウィンドウが開きます。 SetSilentMode(1) は配列を返すだけです。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

通常のサーバーのガンプ ボタンの説明を返します。この段階で、`GetGumpButtonsDescription` が呼び出されます。アクティブなサーバーガンプで動作します。バックパック、マップ、設定、その他のローカル ウィンドウはこのリストには含まれません。 1 回の呼び出しでゲーム スレッド内のデータを読み取ります。呼び出しが異なれば、リストの異なる状態が表示される場合があります。各行には、ButtonID、action、toPage およびグラフィックスが含まれます。ラジオ ボタンは通常の回答ボタンではありません。 SilentMode=0 の場合、空でない結果もテキスト ウィンドウに追加され、テキスト ウィンドウが開きます。 SetSilentMode(1) は配列を返すだけです。

```csharp
case "getgumpbuttonsdescription": return GumpLinesResult(bridge.GetGumpButtonsDescription(Arg(0)));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. GumpLinesResult

`GumpLinesResult` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階では、`TextPrint`、`TextOpen` が呼び出されます。 `SilentMode` のステータスが読み取られるか変更されます。

```csharp
private InjectionValue GumpLinesResult(string[] lines)
        {
            if (lines == null)
                lines = Array.Empty<string>();

            if (state.SilentMode == 0 && lines.Length > 0)
            {
                foreach (string line in lines)
                    bridge.TextPrint(line ?? string.Empty);
                bridge.TextOpen();
            }

            return StringArray(lines);
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GumpLinesResult`.

#### 3. GetGumpButtonsDescription

`GetGumpButtonsDescription` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public string[] GetGumpButtonsDescription(int index) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);
            return gump == null ? Array.Empty<string>() : Descendants(gump)
                .Where(IsButtonControl).Select(DescribeControl).ToArray();
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetGumpButtonsDescription`.

#### 4. TextPrint

`TextPrint` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public void TextPrint(string text)
        {
            if (_textWindow.Count >= MaxTextWindowLines)
                _textWindow.RemoveRange(0,
                    _textWindow.Count - MaxTextWindowLines + 1);
            _textWindow.Add(text ?? string.Empty);
            _textWindowOpen = true;
            Invoke(() =>
            {
                YokoTextWindowGump.Show(_world, _textWindow);
                ReportStatus($"UO.TextPrint: {_textWindow.Count} line(s) visible");
            });
        }
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `TextPrint`.

#### 5. TextOpen

`TextOpen` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public void TextOpen()
        {
            _textWindowOpen = true;
            Invoke(() =>
            {
                YokoTextWindowGump.Show(_world, _textWindow);
                ReportStatus("UO.TextOpen: text window is visible");
            });
        }
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `TextOpen`.

外部コマンドの結果: Array<String> - 通常のボタンの説明。 [] - インデックスが無効であるか、一致する要素がありません。行インデックスは 0 で始まります。 ID コントロールではありません。


## 使用例

### 最初の行を読む

```vb
# 最初の行を読む
#
# 通常のサーバーのガンプ ボタンの説明を返します。
#
# Array<String> - 通常のボタンの説明。 [] - インデックスが無効であるか、一致する要素がありません。行インデックスは 0 で始まります。 ID
# コントロールではありません。

SUB Main()
    # 0 — ウィンドウインデックス。 GetArrayLength は、lines[0] を呼び出す前に文字列の存在を確認します。

    # 0 — ウィンドウインデックス。 GetArrayLength は、lines[0] を呼び出す前に文字列の存在を確認します。
    VAR lines = UO.GetGumpButtonsDescription(0)
    IF GetArrayLength(lines) > 0 THEN
        UO.Print(lines[0])
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 0 — ウィンドウインデックス。 GetArrayLength は、lines[0] を呼び出す前に文字列の存在を確認します。

### 自動ウィンドウなしで全行を通過

```vb
# 自動ウィンドウなしで全行を通過
#
# 通常のサーバーのガンプ ボタンの説明を返します。
#
# Array<String> - 通常のボタンの説明。 [] - インデックスが無効であるか、一致する要素がありません。行インデックスは 0 で始まります。 ID
# コントロールではありません。

SUB Main()
    # SetSilentMode(1) は追加のテキスト ウィンドウを無効にします。この例の明示的な Print は引き続き文字列を出力します。
    # i — 配列インデックス。対応する説明から目的のボタン/スイッチの ID を取得します。

    # SetSilentMode(1) は追加のテキスト ウィンドウを無効にします。この例の明示的な Print は引き続き文字列を出力します。
    UO.SetSilentMode(1)
    VAR lines = UO.GetGumpButtonsDescription(0)
    VAR i = 0
    WHILE i < GetArrayLength(lines)
        UO.Print(lines[i])
        i = i + 1
    WEND
END SUB
```

**パラメーターと実行の説明:**

- SetSilentMode(1) は追加のテキスト ウィンドウを無効にします。この例の明示的な Print は引き続き文字列を出力します。
- i — 配列インデックス。対応する説明から目的のボタン/スイッチの ID を取得します。

### 1 つのスナップショットで同じデータを読み取る

```vb
# 1 つのスナップショットで同じデータを読み取る
#
# 通常のサーバーのガンプ ボタンの説明を返します。
#
# Array<String> - 通常のボタンの説明。 [] - インデックスが無効であるか、一致する要素がありません。行インデックスは 0 で始まります。 ID
# コントロールではありません。

SUB Main()
    # GetGumpInfo は、一致した ID と 3 つの配列を返します。 [4] フィールドには完全な説明が含まれています。 [2] - テキスト、[3] - ボタン。

    # GetGumpInfo は、一致した ID と 3 つの配列を返します。 [4] フィールドには完全な説明が含まれています。 [2] - テキスト、[3] - ボタン。
    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR texts = info[2]
        VAR buttons = info[3]
        VAR controls = info[4]
        UO.Print(STR(GetArrayLength(controls)))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- GetGumpInfo は、一致した ID と 3 つの配列を返します。 [4] フィールドには完全な説明が含まれています。 [2] - テキスト、[3] - ボタン。

---

[ru](API-UO-GetGumpButtonsDescription) · [en](API-UO-GetGumpButtonsDescription-en) · [uk](API-UO-GetGumpButtonsDescription-uk) · [de](API-UO-GetGumpButtonsDescription-de) · [fr](API-UO-GetGumpButtonsDescription-fr) · [it](API-UO-GetGumpButtonsDescription-it) · [es](API-UO-GetGumpButtonsDescription-es) · [zh-tw](API-UO-GetGumpButtonsDescription-zh-tw) · [ja](API-UO-GetGumpButtonsDescription-ja) · [ko](API-UO-GetGumpButtonsDescription-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
