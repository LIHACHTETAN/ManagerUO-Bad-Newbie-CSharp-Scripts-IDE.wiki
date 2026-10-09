# UO.CloseSimpleGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

厳密なインデックスによって閉じることが許可されているサーバー ガンプをローカルで閉じます。

## 正確な構文

```text
UO.CloseSimpleGump(GumpIndex:Any) -> Unit
```

## パラメーター

- `GumpIndex` — 必須 Integer は、0 から GetGumpsCount()-1 までのアクティブ サーバー ガンプのインデックスです。これはGumpID/serialではありません。リスト外の負の数値とインデックスは無効です。ウィンドウを開いたり、閉じたり、並べ替えたりすると、インデックスが変更される可能性があります。続行する前に、GetGumpID/GetGumpSerial を確認してください。

## 戻り値

Unit - 何も返しません。この結果は、サーバーまたは Boolean の確認として解釈できません。

## 動作

- アクティブなサーバーガンプで動作します。バックパック、マップ、設定、その他のローカル ウィンドウはこのリストには含まれません。 1 回の呼び出しでゲーム スレッド内のデータを読み取ります。呼び出しが異なれば、リストの異なる状態が表示される場合があります。
- 無効なインデックスと NoClose は何も変更しません。このコマンドはボタンの応答をサーバーに送信しません。この回答には、SendGumpSelect を使用してください。
- 閉じるとリストとインデックスが変更されます。一括クローズするには、リストを最後のインデックスから最初のインデックスまでたどります。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

厳密なインデックスによって閉じることが許可されているサーバー ガンプをローカルで閉じます。この段階で、`CloseSimpleGump` が呼び出されます。アクティブなサーバーガンプで動作します。バックパック、マップ、設定、その他のローカル ウィンドウはこのリストには含まれません。 1 回の呼び出しでゲーム スレッド内のデータを読み取ります。呼び出しが異なれば、リストの異なる状態が表示される場合があります。無効なインデックスと NoClose は何も変更しません。このコマンドはボタンの応答をサーバーに送信しません。この回答には、SendGumpSelect を使用してください。閉じるとリストとインデックスが変更されます。一括クローズするには、リストを最後のインデックスから最初のインデックスまでたどります。

```csharp
case "closesimplegump":
                    if (bridge is IApiGumpAccess gumpAccess) gumpAccess.CloseGumpAtIndex(Arg(0));
                    else bridge.CloseSimpleGump(Arg(0));
                    return InjectionValue.Unit;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. CloseSimpleGump

`CloseSimpleGump` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public void CloseSimpleGump(int index) => Invoke(() =>
        {
            Gump gump = ResolveGumpUnsafe(index);
            CloseGumpUnsafe(gump);
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `CloseSimpleGump`.

外部コマンドの結果: Unit - 何も返しません。この結果は、サーバーまたは Boolean の確認として解釈できません。


## 使用例

### 最初のウィンドウを閉じます

```vb
# 最初のウィンドウを閉じます
#
# 厳密なインデックスによって閉じることが許可されているサーバー ガンプをローカルで閉じます。
#
# Unit - 何も返しません。この結果は、サーバーまたは Boolean の確認として解釈できません。

SUB Main()
    # 0 はインデックスであり、ID ではありません。ウィンドウが閉じることを禁止している場合、ウィンドウは開いたままになります。

    # 0 はインデックスであり、ID ではありません。ウィンドウが閉じることを禁止している場合、ウィンドウは開いたままになります。
    UO.CloseSimpleGump(0)
END SUB
```

**パラメーターと実行の説明:**

- 0 はインデックスであり、ID ではありません。ウィンドウが閉じることを禁止している場合、ウィンドウは開いたままになります。

### 有効なウィンドウをすべて閉じます

```vb
# 有効なウィンドウをすべて閉じます
#
# 厳密なインデックスによって閉じることが許可されているサーバー ガンプをローカルで閉じます。
#
# Unit - 何も返しません。この結果は、サーバーまたは Boolean の確認として解釈できません。

SUB Main()
    # リバーストラバーサルは、取引終了後のインデックスシフトの影響を軽減します。新しいウィンドウを並行して開く場合は、リストを再度確認してください。

    # リバーストラバーサルは、取引終了後のインデックスシフトの影響を軽減します。新しいウィンドウを並行して開く場合は、リストを再度確認してください。
    VAR i = UO.GetGumpsCount() - 1
    WHILE i >= 0
        UO.CloseSimpleGump(i)
        i = i - 1
    WEND
END SUB
```

**パラメーターと実行の説明:**

- リバーストラバーサルは、取引終了後のインデックスシフトの影響を軽減します。新しいウィンドウを並行して開く場合は、リストを再度確認してください。

### 閉じる前に情報を保存する

```vb
# 閉じる前に情報を保存する
#
# 厳密なインデックスによって閉じることが許可されているサーバー ガンプをローカルで閉じます。
#
# Unit - 何も返しません。この結果は、サーバーまたは Boolean の確認として解釈できません。

SUB Main()
    # info[1] - GumpID を保存しました。アクションは何も返さないため、結果は変数に代入されません。

    # info[1] - GumpID を保存しました。アクションは何も返さないため、結果は変数に代入されません。
    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        UO.CloseSimpleGump(0)
        UO.Print(Hex(info[1]))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- info[1] - GumpID を保存しました。アクションは何も返さないため、結果は変数に代入されません。

---

[ru](API-UO-CloseSimpleGump) · [en](API-UO-CloseSimpleGump-en) · [uk](API-UO-CloseSimpleGump-uk) · [de](API-UO-CloseSimpleGump-de) · [fr](API-UO-CloseSimpleGump-fr) · [it](API-UO-CloseSimpleGump-it) · [es](API-UO-CloseSimpleGump-es) · [zh-tw](API-UO-CloseSimpleGump-zh-tw) · [ja](API-UO-CloseSimpleGump-ja) · [ko](API-UO-CloseSimpleGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
