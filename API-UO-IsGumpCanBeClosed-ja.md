# UO.IsGumpCanBeClosed

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

サーバーガンプをローカルで右クリックして閉じることが許可されているかどうかを確認します。

## 正確な構文

```text
UO.IsGumpCanBeClosed(GumpIndex:Any) -> Integer
```

## パラメーター

- `GumpIndex` — 必須 Integer は、0 から GetGumpsCount()-1 までのアクティブ サーバー ガンプのインデックスです。これはGumpID/serialではありません。リスト外の負の数値とインデックスは無効です。ウィンドウを開いたり、閉じたり、並べ替えたりすると、インデックスが変更される可能性があります。続行する前に、GetGumpID/GetGumpSerial を確認してください。

## 戻り値

Integer — 1 (ウィンドウが存在し、CanCloseWithRightClick が有効な場合)。それ以外の場合は0。これは、Cancel ボタンが閉じられたり、存在したりすることによるものではありません。

## 動作

- アクティブなサーバーガンプで動作します。バックパック、マップ、設定、その他のローカル ウィンドウはこのリストには含まれません。 1 回の呼び出しでゲーム スレッド内のデータを読み取ります。呼び出しが異なれば、リストの異なる状態が表示される場合があります。
- NoClose は CloseSimpleGump を禁止します。 ButtonID をサーバーに送信する機能は別のアクションです。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

サーバーガンプをローカルで右クリックして閉じることが許可されているかどうかを確認します。

登録フォーム:
```text
UO.IsGumpCanBeClosed(GumpIndex:Any) -> Integer
```

アクティブなサーバーガンプで動作します。バックパック、マップ、設定、その他のローカル ウィンドウはこのリストには含まれません。 1 回の呼び出しでゲーム スレッド内のデータを読み取ります。呼び出しが異なれば、リストの異なる状態が表示される場合があります。

テストされたフラグメント C#:
```csharp
case "isgumpcanbeclosed": return new InjectionValue(bridge.IsGumpCanBeClosed(Arg(0)));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. IsGumpCanBeClosed

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

NoClose は CloseSimpleGump を禁止します。 ButtonID をサーバーに送信する機能は別のアクションです。

テストされたフラグメント C#:
```csharp
public int IsGumpCanBeClosed(int index) => Invoke(() => ServerGumpsUnsafe().ElementAtOrDefault(index)?.CanCloseWithRightClick == true ? 1 : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `IsGumpCanBeClosed`.

Integer — 1 (ウィンドウが存在し、CanCloseWithRightClick が有効な場合)。それ以外の場合は0。これは、Cancel ボタンが閉じられたり、存在したりすることによるものではありません。


## 使用例

### 条件付き終了

```vb
# 条件付き終了
#
# サーバーガンプをローカルで右クリックして閉じることが許可されているかどうかを確認します。
#
# Integer — 1 (ウィンドウが存在し、CanCloseWithRightClick が有効な場合)。それ以外の場合は0。これは結果ではありません
# 閉じていて、Cancelボタンが存在しない。

SUB Main()
    # 0 — ウィンドウインデックス。検証と閉鎖は別の課題です。インデックスはそれらの間で変わる可能性があります。

    IF UO.IsGumpCanBeClosed(0) THEN
        UO.CloseSimpleGump(0)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 0 — ウィンドウインデックス。検証と閉鎖は別の課題です。インデックスはそれらの間で変わる可能性があります。

### ショークローズ禁止

```vb
# ショークローズ禁止
#
# サーバーガンプをローカルで右クリックして閉じることが許可されているかどうかを確認します。
#
# Integer — 1 (ウィンドウが存在し、CanCloseWithRightClick が有効な場合)。それ以外の場合は0。これは結果ではありません
# 閉じていて、Cancelボタンが存在しない。

SUB Main()
    # 既存のウィンドウの closable=0 は、ウィンドウが存在しないことを意味するのではなく、閉じることが禁止されていることを意味します。

    IF UO.GetGumpsCount() > 0 THEN
        VAR closable = UO.IsGumpCanBeClosed(0)
        UO.Print(STR(closable))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 既存のウィンドウの closable=0 は、ウィンドウが存在しないことを意味するのではなく、閉じることが禁止されていることを意味します。

### 無効なインデックス

```vb
# 無効なインデックス
#
# サーバーガンプをローカルで右クリックして閉じることが許可されているかどうかを確認します。
#
# Integer — 1 (ウィンドウが存在し、CanCloseWithRightClick が有効な場合)。それ以外の場合は0。これは結果ではありません
# 閉じていて、Cancelボタンが存在しない。

SUB Main()
    # -1 はこのインデックス コマンドには無効であり、結果は 0 になります。これは最後のウィンドウ選択ではありません。

    VAR result = UO.IsGumpCanBeClosed(-1)
    UO.Print(STR(result))
END SUB
```

**パラメーターと実行の説明:**

- -1 はこのインデックス コマンドには無効であり、結果は 0 になります。これは最後のウィンドウ選択ではありません。

---

[ru](API-UO-IsGumpCanBeClosed) · [en](API-UO-IsGumpCanBeClosed-en) · [uk](API-UO-IsGumpCanBeClosed-uk) · [de](API-UO-IsGumpCanBeClosed-de) · [fr](API-UO-IsGumpCanBeClosed-fr) · [it](API-UO-IsGumpCanBeClosed-it) · [es](API-UO-IsGumpCanBeClosed-es) · [zh-tw](API-UO-IsGumpCanBeClosed-zh-tw) · [ja](API-UO-IsGumpCanBeClosed-ja) · [ko](API-UO-IsGumpCanBeClosed-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
