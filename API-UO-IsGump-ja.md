# UO.IsGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

少なくとも 1 つのアクティブなサーバー ガンプがあるかどうかを確認します。

## 正確な構文

```text
UO.IsGump() -> Integer
```

## パラメーター

引数はありません。

## 戻り値

Integer — 1、リストが空でない場合。空の場合は0。これは、ウィンドウの数ではなく、空き状況を示すものです。

## 動作

- アクティブなサーバーガンプで動作します。バックパック、マップ、設定、その他のローカル ウィンドウはこのリストには含まれません。 1 回の呼び出しでゲーム スレッド内のデータを読み取ります。呼び出しが異なれば、リストの異なる状態が表示される場合があります。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

少なくとも 1 つのアクティブなサーバー ガンプがあるかどうかを確認します。

登録フォーム:
```text
UO.IsGump() -> Integer
```

アクティブなサーバーガンプで動作します。バックパック、マップ、設定、その他のローカル ウィンドウはこのリストには含まれません。 1 回の呼び出しでゲーム スレッド内のデータを読み取ります。呼び出しが異なれば、リストの異なる状態が表示される場合があります。

テストされたフラグメント C#:
```csharp
case "isgump": return new InjectionValue(bridge.GetGumpCount() > 0 ? 1 : 0);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. GetGumpCount

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

アクティブなサーバーガンプで動作します。バックパック、マップ、設定、その他のローカル ウィンドウはこのリストには含まれません。 1 回の呼び出しでゲーム スレッド内のデータを読み取ります。呼び出しが異なれば、リストの異なる状態が表示される場合があります。

テストされたフラグメント C#:
```csharp
public int GetGumpCount() => Invoke(() => ServerGumpsUnsafe().Count);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetGumpCount`.

Integer — 1、リストが空でない場合。空の場合は0。これは、ウィンドウの数ではなく、空き状況を示すものです。


## 使用例

### 条件付き読み取り

```vb
# 条件付き読み取り
#
# 少なくとも 1 つのアクティブなサーバー ガンプがあるかどうかを確認します。
#
# Integer — 1、リストが空でない場合。空の場合は0。これは、ウィンドウの数ではなく、空き状況を示すものです。

SUB Main()
    # 議論はありません。 GetGumpInfo(0) は最初の要素を読み取り、ウィンドウが開いている場合は空の配列を返す場合があります。
    # すでに閉店しています。

    IF UO.IsGump() THEN
        VAR info = UO.GetGumpInfo(0)
        UO.Print(GetArrayLength(info))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 議論はありません。 GetGumpInfo(0) は最初の要素を読み取り、ウィンドウがすでに閉じられている場合は空の配列を返す場合があります。

### 数量と在庫状況を区別する

```vb
# 数量と在庫状況を区別する
#
# 少なくとも 1 つのアクティブなサーバー ガンプがあるかどうかを確認します。
#
# Integer — 1、リストが空でない場合。空の場合は0。これは、ウィンドウの数ではなく、空き状況を示すものです。

SUB Main()
    # 3 つの安定したウィンドウ present=1、count=3。

    VAR present = UO.IsGump()
    VAR count = UO.GetGumpsCount()
    UO.Print(STR(present) + '/' + STR(count))
END SUB
```

**パラメーターと実行の説明:**

- 3 つの安定したウィンドウ present=1、count=3。

### 待ち時間が限られている

```vb
# 待ち時間が限られている
#
# 少なくとも 1 つのアクティブなサーバー ガンプがあるかどうかを確認します。
#
# Integer — 1、リストが空でない場合。空の場合は0。これは、ウィンドウの数ではなく、空き状況を示すものです。

SUB Main()
    # 約 3000 ミリ秒以上待機せず、50 ミリ秒ごとに確認してください。最後のpresentショー
    # 待機後の状態。

    VAR started = Now()
    WHILE UO.IsGump() = 0 AND Now() - started < 3000
        WAIT(50)
    WEND
    VAR present = UO.IsGump()
END SUB
```

**パラメーターと実行の説明:**

- 約 3000 ミリ秒以上待機せず、50 ミリ秒ごとに確認してください。最後のpresentは待機後のステータスを示します。

---

[ru](API-UO-IsGump) · [en](API-UO-IsGump-en) · [uk](API-UO-IsGump-uk) · [de](API-UO-IsGump-de) · [fr](API-UO-IsGump-fr) · [it](API-UO-IsGump-it) · [es](API-UO-IsGump-es) · [zh-tw](API-UO-IsGump-zh-tw) · [ja](API-UO-IsGump-ja) · [ko](API-UO-IsGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
