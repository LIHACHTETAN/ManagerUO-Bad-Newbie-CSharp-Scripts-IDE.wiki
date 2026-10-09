# UO.ClearInfoWindow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

クライアントのテキストウィンドウの行をクリアします。

## 正確な構文

```text
UO.ClearInfoWindow() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 戻り値はありません。

## 動作

- TextClear はバッファをクリアします。ウィンドウが開いている場合は、空のコンテンツでウィンドウを更新します。窓は必ずしも閉まるわけではありません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

クライアントのテキストウィンドウの行をクリアします。この段階で、`TextClear` が呼び出されます。 TextClear はバッファをクリアします。ウィンドウが開いている場合は、空のコンテンツでウィンドウを更新します。窓は必ずしも閉まるわけではありません。

```csharp
case "clearinfowindow": bridge.TextClear(); return InjectionValue.Unit;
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

外部コマンドの結果: Unit - 戻り値なし。


## 使用例

### クリア状態

```vb
# クリア状態
#
# クライアントのテキストウィンドウの行をクリアします。
#
# Unit - 戻り値はありません。

SUB Main()
    # クライアントのテキストウィンドウの行をクリアします。

    # クライアントのテキストウィンドウの行をクリアします。
    UO.ClearInfoWindow()
END SUB
```

**パラメーターと実行の説明:**

- クライアントのテキストウィンドウの行をクリアします。

### セットアップ後クリア

```vb
# セットアップ後クリア
#
# クライアントのテキストウィンドウの行をクリアします。
#
# Unit - 戻り値はありません。

SUB Main()
    # 以前に追加したテキスト ウィンドウの行をクリアします。

    # 以前に追加したテキスト ウィンドウの行をクリアします。
    UO.FillInfoWindow('status')
    UO.ClearInfoWindow()
END SUB
```

**パラメーターと実行の説明:**

- 以前に追加したテキスト ウィンドウの行をクリアします。

### 再洗浄

```vb
# 再洗浄
#
# クライアントのテキストウィンドウの行をクリアします。
#
# Unit - 戻り値はありません。

SUB Main()
    # 空のセットをクリアすることは許容され、新しい設定は作成されません。

    # 空のセットをクリアすることは許容され、新しい設定は作成されません。
    UO.ClearInfoWindow()
    UO.ClearInfoWindow()
END SUB
```

**パラメーターと実行の説明:**

- 空のセットをクリアすることは許容され、新しい設定は作成されません。

---

[ru](API-UO-ClearInfoWindow) · [en](API-UO-ClearInfoWindow-en) · [uk](API-UO-ClearInfoWindow-uk) · [de](API-UO-ClearInfoWindow-de) · [fr](API-UO-ClearInfoWindow-fr) · [it](API-UO-ClearInfoWindow-it) · [es](API-UO-ClearInfoWindow-es) · [zh-tw](API-UO-ClearInfoWindow-zh-tw) · [ja](API-UO-ClearInfoWindow-ja) · [ko](API-UO-ClearInfoWindow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
