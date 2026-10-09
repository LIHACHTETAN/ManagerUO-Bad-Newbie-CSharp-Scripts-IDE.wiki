# UO.PartyMembersList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

Bridge は、Party.Members の空でないエントリをフィルターし、リスト順に serial に保存します。

## 正確な構文

```text
UO.PartyMembersList() -> Any
```

## パラメーター

引数はありません。

## 戻り値

Array Integer serial ローカル Party.Members のメンバー。空のエントリ/Serial=0 は除外されます。配列は空である可能性があります。

## 動作

- Bridge は、Party.Members の空でないエントリをフィルターし、リスト順に serial に保存します。この呼び出しではサーバーからグループが更新されず、メンバーも招待されません。
- 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

Bridge は、Party.Members の空でないエントリをフィルターし、リスト順に serial に保存します。

Bridge は、Party.Members の空でないエントリをフィルターし、リスト順に serial に保存します。この呼び出しではサーバーからグループが更新されず、メンバーも招待されません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. PartyMembersList

Bridge は、Party.Members の空でないエントリをフィルターし、リスト順に serial に保存します。この呼び出しではサーバーからグループが更新されず、メンバーも招待されません。

Array Integer serial ローカル Party.Members のメンバー。空のエントリ/Serial=0 は除外されます。配列は空である可能性があります。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `PartyMembersList`.

現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。


## 使用例

### 直接電話

```vb
# 直接電話
#
# Bridge は、Party.Members の空でないエントリをフィルターし、リスト順に serial に保存します。
#
# Array Integer serial ローカル Party.Members のメンバー。空のエントリ/Serial=0
# は除外されます。配列は空である可能性があります。

Sub Main()
    # Bridge は、Party.Members の空でないエントリをフィルターし、リスト順に serial に保存します。

    # Bridge は、Party.Members の空でないエントリをフィルターし、リスト順に serial に保存します。
    Dim members = UO.PartyMembersList()
    UO.Print(UO.GetArrayLength(members))
End Sub
```

**パラメーターと実行の説明:**

- Bridge は、Party.Members の空でないエントリをフィルターし、リスト順に serial に保存します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# Bridge は、Party.Members の空でないエントリをフィルターし、リスト順に serial に保存します。
#
# Array Integer serial ローカル Party.Members のメンバー。空のエントリ/Serial=0
# は除外されます。配列は空である可能性があります。

Sub Main()
    # Bridge は、Party.Members の空でないエントリをフィルターし、リスト順に serial に保存します。チャレンジ
    # サーバーからグループを更新せず、参加者を招待しません。

    # Bridge は、Party.Members の空でないエントリをフィルターし、リスト順に serial に保存します。この呼び出しではサーバーからグループが更新されず、メンバーも招待されません。
    Dim members = UO.PartyMembersList()
    If UO.GetArrayLength(members) > 0 Then
        UO.Print(Hex(members[0]))
    End If
End Sub
```

**パラメーターと実行の説明:**

- Bridge は、Party.Members の空でないエントリをフィルターし、リスト順に serial に保存します。この呼び出しではサーバーからグループが更新されず、メンバーも招待されません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# Bridge は、Party.Members の空でないエントリをフィルターし、リスト順に serial に保存します。
#
# Array Integer serial ローカル Party.Members のメンバー。空のエントリ/Serial=0
# は除外されます。配列は空である可能性があります。

Sub Main()
    # 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。別々の
    # 測定値ではさまざまな状態がわかります。

    # 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。
    Dim before = UO.PartyMembersList()
    UO.Wait(500)
    Dim after = UO.PartyMembersList()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**パラメーターと実行の説明:**

- 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

---

[ru](API-UO-PartyMembersList) · [en](API-UO-PartyMembersList-en) · [uk](API-UO-PartyMembersList-uk) · [de](API-UO-PartyMembersList-de) · [fr](API-UO-PartyMembersList-fr) · [it](API-UO-PartyMembersList-it) · [es](API-UO-PartyMembersList-es) · [zh-tw](API-UO-PartyMembersList-zh-tw) · [ja](API-UO-PartyMembersList-ja) · [ko](API-UO-PartyMembersList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
