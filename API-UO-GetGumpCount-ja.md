# UO.GetGumpCount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

短縮版 GetGumpsCount: アクティブなサーバー ガンプの数。

## 正確な構文

```text
UO.GetGumpCount() -> Integer
```

## パラメーター

引数はありません。

## 戻り値

Integer >= 0 - 最後のウィンドウのインデックスではなく、ウィンドウの数です。 0 - リストは空です。

## 動作

- アクティブなサーバーガンプで動作します。バックパック、マップ、設定、その他のローカル ウィンドウはこのリストには含まれません。 1 回の呼び出しでゲーム スレッド内のデータを読み取ります。呼び出しが異なれば、リストの異なる状態が表示される場合があります。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. GetGumpCount

短縮版 GetGumpsCount: アクティブなサーバー ガンプの数。この段階で、`GetGumpCount` が呼び出されます。アクティブなサーバーガンプで動作します。バックパック、マップ、設定、その他のローカル ウィンドウはこのリストには含まれません。 1 回の呼び出しでゲーム スレッド内のデータを読み取ります。呼び出しが異なれば、リストの異なる状態が表示される場合があります。

```csharp
public int GetGumpCount() => bridge.GetGumpCount();
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetGumpCount`.

#### 2. GetGumpCount

`GetGumpCount` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int GetGumpCount() => Invoke(() => ServerGumpsUnsafe().Count);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetGumpCount`.

外部コマンドの結果: Integer >= 0 - 最後のウィンドウのインデックスではなく、ウィンドウの数。 0 - リストは空です。


## 使用例

### 窓をチェックする

```vb
# 窓をチェックする
#
# 短縮版 GetGumpsCount: アクティブなサーバー ガンプの数。
#
# Integer >= 0 - 最後のウィンドウのインデックスではなく、ウィンドウの数です。 0 - リストは空です。

SUB Main()
    # 議論はありません。 count=0 は、現在のリストにサーバー ウィンドウがないことを意味します。

    # 議論はありません。 count=0 は、現在のリストにサーバー ウィンドウがないことを意味します。
    VAR count = UO.GetGumpsCount()
    IF count = 0 THEN
        UO.Print('No server gumps')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 議論はありません。 count=0 は、現在のリストにサーバー ウィンドウがないことを意味します。

### リスト ID

```vb
# リスト ID
#
# 短縮版 GetGumpsCount: アクティブなサーバー ガンプの数。
#
# Integer >= 0 - 最後のウィンドウのインデックスではなく、ウィンドウの数です。 0 - リストは空です。

SUB Main()
    # i は、0 を持つインデックスです。結果の ID は、リスト内の位置ではなく、ウィンドウのタイプを識別します。
    # ウォーク中にウィンドウが変更された場合、リストを再度読み取る必要があります。 count はインターフェイスをブロックしません。

    # i は、0 を持つインデックスです。結果の ID は、リスト内の位置ではなく、ウィンドウのタイプを識別します。
    VAR count = UO.GetGumpsCount()
    VAR i = 0
    WHILE i < count
        UO.Print(Hex(UO.GetGumpID(i)))
        i = i + 1
    WEND
END SUB
```

**パラメーターと実行の説明:**

- i は、0 を持つインデックスです。結果の ID は、リスト内の位置ではなく、ウィンドウのタイプを識別します。
- ウォーク中にウィンドウが変更された場合、リストを再度読み取る必要があります。 count はインターフェイスをブロックしません。

### リストの最後の要素を読み取ります

```vb
# リストの最後の要素を読み取ります
#
# 短縮版 GetGumpsCount: アクティブなサーバー ガンプの数。
#
# Integer >= 0 - 最後のウィンドウのインデックスではなく、ウィンドウの数です。 0 - リストは空です。

SUB Main()
    # count-1 — 現在のリストの最後のインデックスであり、最新のウィンドウを保証するものではありません。 info 読み取る前にウィンドウが消えた場合は空です。

    # count-1 — 現在のリストの最後のインデックスであり、最新のウィンドウを保証するものではありません。 info 読み取る前にウィンドウが消えた場合は空です。
    VAR count = UO.GetGumpsCount()
    IF count > 0 THEN
        VAR info = UO.GetGumpInfo(count - 1)
        UO.Print(GetArrayLength(info))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- count-1 — 現在のリストの最後のインデックスであり、最新のウィンドウを保証するものではありません。 info 読み取る前にウィンドウが消えた場合は空です。

---

[ru](API-UO-GetGumpCount) · [en](API-UO-GetGumpCount-en) · [uk](API-UO-GetGumpCount-uk) · [de](API-UO-GetGumpCount-de) · [fr](API-UO-GetGumpCount-fr) · [it](API-UO-GetGumpCount-it) · [es](API-UO-GetGumpCount-es) · [zh-tw](API-UO-GetGumpCount-zh-tw) · [ja](API-UO-GetGumpCount-ja) · [ko](API-UO-GetGumpCount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
