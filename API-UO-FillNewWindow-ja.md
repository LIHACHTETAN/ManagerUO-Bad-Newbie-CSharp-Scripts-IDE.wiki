# UO.FillNewWindow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

テキスト ウィンドウをクリアし、1 行追加して表示します。

## 正確な構文

```text
UO.FillNewWindow(S:Any) -> Unit
```

## パラメーター

- `S` — 文字列テキスト。値は String に変換されます。

## 戻り値

Unit - 戻り値はありません。

## 動作

- TextPrint の前に、TextClear が実行されます。以前に蓄積された行は削除されます。
- TextPrint は行を追加し、YokoTextWindowGump 自体を表示します。 TextOpen はオープン状態を確保します。バッファがオーバーフローすると、最も古い行が削除されます。これは、サーバー gump や UO.GetInfo ではなく、別のテキスト ウィンドウです。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

テキスト ウィンドウをクリアし、1 行追加して表示します。この段階では、`TextClear`、`TextPrint`、`TextOpen` が呼び出されます。 TextPrint の前に、TextClear が実行されます。以前に蓄積された行は削除されます。 TextPrint は行を追加し、YokoTextWindowGump 自体を表示します。 TextOpen はオープン状態を確保します。バッファがオーバーフローすると、最も古い行が削除されます。これは、サーバー gump や UO.GetInfo ではなく、別のテキスト ウィンドウです。

```csharp
case "fillnewwindow": bridge.TextClear(); bridge.TextPrint(Text(0)); bridge.TextOpen(); return InjectionValue.Unit;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. TextClear

`TextClear` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public void TextClear()
        {
            _textWindow.Clear();
            if (_textWindowOpen)
                Invoke(() => YokoTextWindowGump.Show(_world, _textWindow));
        }
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `TextClear`.

#### 3. TextPrint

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

#### 4. TextOpen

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

外部コマンドの結果: Unit - 戻り値なし。


## 使用例

### 行を表示

```vb
# 行を表示
#
# テキスト ウィンドウをクリアし、1 行追加して表示します。
#
# Unit - 戻り値はありません。

SUB Main()
    # テキストはクライアントのテキスト ウィンドウに送信されます。

    # テキストはクライアントのテキスト ウィンドウに送信されます。
    UO.FillNewWindow('Status ready')
END SUB
```

**パラメーターと実行の説明:**

- テキストはクライアントのテキスト ウィンドウに送信されます。

### 変数からのテキスト

```vb
# 変数からのテキスト
#
# テキスト ウィンドウをクリアし、1 行追加して表示します。
#
# Unit - 戻り値はありません。

SUB Main()
    # ラインはローカルの現在の HP から形成されます。

    # ラインはローカルの現在の HP から形成されます。
    VAR status = 'HP: '+STR(UO.GetHP())
    UO.FillNewWindow(status)
END SUB
```

**パラメーターと実行の説明:**

- ラインはローカルの現在の HP から形成されます。

### 連続した 2 行

```vb
# 連続した 2 行
#
# テキスト ウィンドウをクリアし、1 行追加して表示します。
#
# Unit - 戻り値はありません。

SUB Main()
    # 2 番目のコマンドは内容を置き換えます。second は残ります。

    # 2 番目のコマンドは内容を置き換えます。second は残ります。
    UO.FillNewWindow('first')
    UO.FillNewWindow('second')
END SUB
```

**パラメーターと実行の説明:**

- 2 番目のコマンドは内容を置き換えます。second は残ります。

---

[ru](API-UO-FillNewWindow) · [en](API-UO-FillNewWindow-en) · [uk](API-UO-FillNewWindow-uk) · [de](API-UO-FillNewWindow-de) · [fr](API-UO-FillNewWindow-fr) · [it](API-UO-FillNewWindow-it) · [es](API-UO-FillNewWindow-es) · [zh-tw](API-UO-FillNewWindow-zh-tw) · [ja](API-UO-FillNewWindow-ja) · [ko](API-UO-FillNewWindow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
