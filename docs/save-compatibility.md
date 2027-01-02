<!-- Modified by NetHackJP contributor @satokiyon; latest change date: 2027-01-02. -->
# NetHack 本家と NetHackJP のセーブデータ互換性リファレンス

本ドキュメントは、NetHack 本家（`upstream-base` / NetHack 5.0 系）と日本語化版 `NetHackJP`（`main`）の間における、**セーブファイル・bones ファイル・チェックポイント（保険）ファイル**の内部構造、読み書き処理、および互換性・非互換箇所を整理したリファレンスである。

---

## 1. 概要・互換性早見表

### 1.1. 結論サマリー

* **バイナリ構造レベルの非互換要因は 1 箇所のみ**：`include/global.h` でフルーツ名バッファ定数 `PL_FSIZ` を **32 → 64 バイト**に拡張していること（詳細は [DEVELOPMENT.md §4.18](../DEVELOPMENT.md)）。
* **本家 → NetHackJP（同一 OS・アーキテクチャ間）**：
  * **セーブファイル / bones ファイル**：読み込み可能（`version.c` / `restore.c` の自動マイグレーションにより旧 32 バイト形式を 64 バイト形式へ変換して復元する）。
  * **チェックポイント（`0lock`）**：**クロス復旧は不可**（`recover_savefile()` がヘッダのみ自バイナリ仕様で書き換え、本体ストリームを生コピーするため不整合が起きる）。
* **NetHackJP → 本家（同一 OS・アーキテクチャ間）**：
  * **セーブファイル / bones ファイル / チェックポイント**：**すべて読み込み不可**（`critical_sizes[]` の `struct fruit` サイズが +32 バイト不一致となるため本家側で即座に拒否・破棄される）。
* **その他すべての保存構造体・バージョン判定値**：`struct flag` / `struct you` / `struct obj` / `struct monst` / `VERSION_NUMBER` / `VERSION_FEATURES` / `VERSION_SANITY1` 等はすべて本家と完全一致している。

### 1.2. 互換性マトリクス（同一 OS・同一アーキテクチャ間）

| ファイル種別 | 本家 → NetHackJP | NetHackJP → 本家 | 主な要因・補足 |
| :--- | :---: | :---: | :--- |
| **セーブファイル** | ○（自動マイグレーション） | ×（読込拒否） | `PL_FSIZ`（32B vs 64B）による `struct fruit`・`svp.pl_fruit` のサイズ差。ただし `sfctool` 変換形式では注意あり（§4.3） |
| **bones ファイル** | ○（自動マイグレーション） | ×（破棄される） | `savebones()` が `store_version()` と `savefruitchn()` を含むため、セーブと同じく `struct fruit` のサイズ差が影響 |
| **チェックポイント (`0lock`)** | ×（クロス復旧で破損） | ×（クロス復旧で破損） | `recover_savefile()` が自バイナリの `store_version()` でヘッダを上書きし、本体を生コピーするため（§3.3・§4.3） |

> [!NOTE]
> 上記は **同一プラットフォーム・同一データモデル間**（例：Windows x64 同士、Linux x64 同士）での比較である。異なる OS 間（Windows ↔ Linux）については、本家 NetHack 自体の仕様としてバイナリ直接互換はない（§2 参照）。

---

## 2. 本家 NetHack 5.0 自体の仕様・制約（前提条件）

NetHackJP 固有の非互換と切り分けるため、まず本家 NetHack 5.0 の永続化基盤が持つ前提仕様を整理する。

### 2.1. 共通シリアライズ基盤（`Sfo_*` / `Sfi_*`）

NetHack 5.0 では、セーブ・bones・チェックポイントのすべてが以下の抽象化レイヤーを経由する。

* **宣言・マクロ**：`include/savefile.h`、`include/sfmacros.h`、`include/sfprocs.h`
* **実装**：`src/sfbase.c`（基本型 I/O）、`src/sfstruct.c`（構造体 I/O、`historical_sfo_*` / `historical_sfi_*`）
* **フォーマット識別子（`indicate-format`）**：
  * `'h'`（`nhfp->structlevel == TRUE`）：通常の高速な構造体単位バイナリ形式（`bwrite` / `mread` によるバッファ I/O）
  * `'a'`（`exportascii`）：フィールドレベルのポータブル／テキスト変換用形式（`sfctool` / `nh_sfconvert()`）

### 2.2. OS・データモデル・圧縮方式の制約

* **データモデル依存**：`store_critical_bytes()` が `short` / `int` / `long` / `long long` / `genericptr_t` および全保存対象構造体の `sizeof` を先頭に記録する。
  * Windows x64 は `IL32LLP64`（`long` = 4 バイト）、Linux x64 は `I32LP64`（`long` = 8 バイト）であるため、本家同士であっても OS 間の直接読み込みは `SF_DM_*` エラーとなる（相互移行には本家の `sfctool` / `nh_sfconvert()` を要する）。
* **圧縮方式の違い**：
  * Linux（`sys/unix/hints/linux.501` / `linux-jp`）：`COMPRESS="/bin/gzip"` + `COMPRESS_EXTENSION=".gz"`
  * Windows（MSVC ビルド）：デフォルト非圧縮または `ZLIB_COMP`
* **バージョン・機能・エンティティ検証（`struct version_info`）**：
  * `src/mdlib.c::make_version()` で生成され、`src/version.c::check_version()` で照合される。
  * `incarnation`（`VERSION_NUMBER`）：メジャー / マイナー / パッチ / エディットレベル
  * `feature_set`（`VERSION_FEATURES`）：`MAIL_STRUCTURES`（bit 6）、color（bit 17）、`INSURANCE`（bit 18）、`SCORE_ON_BOTL`（bit 19、`IGNORED_FEATURES` で無視）
  * `entity_count`（`VERSION_SANITY1`）：`(NROFARTIFACTS << 24) | (NUM_OBJECTS << 12) | NUMMONS`

---

## 3. 各ファイル種別の構造と読み書き処理

```mermaid
flowchart TD
    subgraph Save["セーブファイル (save.c / restore.c)"]
        S1["1. store_version()<br/>indicate + critical_sizes[] + version_info"]
        S2["2. store_plname_in_file()<br/>PL_NSIZ_PLUS (49B)"]
        S3["3. savelev() [現在階層]"]
        S4["4. savegamestate()<br/>★ svp.pl_fruit[PL_FSIZ] / savefruitchn()"]
        S5["5. savelev() ループ [他階層]"]
        S1 --> S2 --> S3 --> S4 --> S5
    end

    subgraph Bones["bones ファイル (bones.c)"]
        B1["1. store_version()<br/>★ critical_sizes[struct fruit]"]
        B2["2. ancestor-nhuuid + bonesid"]
        B3["3. savefruitchn()<br/>★ struct fruit"]
        B4["4. savelev() [死亡階層]"]
        B1 --> B2 --> B3 --> B4
    end

    subgraph Checkpoint["チェックポイント 0lock (save.c / files.c)"]
        C1["1. hackpid + currlev + savefile_name"]
        C2["2. store_version()<br/>★ critical_sizes[struct fruit]"]
        C3["3. store_plname_in_file()"]
        C4["4. savegamestate()<br/>★ svp.pl_fruit / savefruitchn()"]
        C1 --> C2 --> C3 --> C4
    end
```

*(図中の `★` は NetHackJP でバイナリ構造差分が発生している箇所)*

### 3.1. セーブファイル（`src/save.c` / `src/restore.c`）

| 順序 | セクション | 書き出し処理 | 読み込み処理 | 主な内容・サイズ |
| :--- | :--- | :--- | :--- | :--- |
| 1 | フォーマット & サイズ検証 | `store_version()` → `store_critical_bytes()` (`src/version.c`) | `uptodate()` → `compare_critical_bytes()` (`src/version.c`) | `indicate-format` (1B)、`count-critical_sizes` (1B)、`critical_sizes[]` 各要素の `sizeof`（1B×要素数、末尾は `SAVEFILE_REVISION_LEVEL`） |
| 2 | バージョン情報 | `Sfo_version_info()` | `Sfi_version_info()` → `check_version()` | `incarnation`, `feature_set`, `entity_count` |
| 3 | プレイヤー識別ヘッダ | `store_plname_in_file()` (`src/save.c`) | `restore_plname_from_file()` | `int` 長さ + `hero[PL_NSIZ_PLUS]` (49B)：`name\0role-race-gend-algn` + プレイモード文字 |
| 4 | 現在階層 | `savelev()` → `savelev_core()` | `getlev()` | `hackpid`, `dlvl`, 地形 `rm[][]`, `lastseentyp[][]`, `updest`/`dndest`, `levelflags`, 扉座標, 泡/雲, 墓地 `cemetery`, タイマー/光源, モンスター鎖 (`savemonchn`), 階段, オブジェクト鎖 (`saveobjchn`), 罠, 刻印 (`save_engravings`), 損傷修復 (`savedamage`), 領域 (`save_regions`) |
| 5 | ゲーム状態全体 | `savegamestate()` (`src/save.c`) | `restgamestate()` (`src/restore.c`) | `uid`, `nhuuid`, `moves`, `context`, `flags` (`struct flag`), `wreserve`/`wtreserved`, `u` (`struct you`), `ubirthday`/`realtime`, `killers`, グローバルタイマー/光源, 所持品/移動中オブジェクト/移動中モンスター/ペット鎖, `mvitals[]`, `dungeon`, `levchn`, `quest_status`, `spl_book[]`, `artifacts`, `oracles`, `svp.pl_character` (32B), **`svp.pl_fruit` (`PL_FSIZ`)**, **`savefruitchn()`**, `savenames()`, `msghistory`, `gamelog`, `luadata` |
| 6 | 他階層データ | `savelev()` ループ | `getlev()` ループ | 訪問済み各階層の `ledger_no` (`xint8`) + 階層データ |

### 3.2. bones ファイル（`src/bones.c`）

死亡階層の再利用データとして `savebones()` が書き出し、`getbones()` が読み込む。

1. `store_version(nhfp)`（`critical_sizes[]` + `version_info`）
2. `ancestor-nhuuid`（`svn.nhuuid`）
3. `bones_count` (1B) + `bonesid`（`DD.nnn` 形式の階層識別子）
4. **`savefruitchn(nhfp)`** / **`loadfruitchn(nhfp)`**（その階層に存在するカスタムフルーツ名テーブル）
5. `savelev(nhfp, ledger_no(&u.uz))` / `getlev()`（死亡階層のマップ・ゴースト・墓石・遺品等）

読み込み時は `validate(nhfp, gb.bones, FALSE, 0) != SF_UPTODATE` になると、通常プレイでは bones ファイルを自動破棄する。

### 3.3. チェックポイント（保険ファイル `0lock`）と復旧処理

`INSURANCE` 有効時、階層移動や一定間隔ごとに `src/save.c::savestateinlock()` がレベル 0 ファイル（`0lock` 等）へゲーム状態を書き出し、クラッシュ後の起動時に `src/files.c::recover_savefile()`（または外部ユーティリティ `util/recover.c`）がセーブファイルへ再構成する。

* **書き出し構造（`savestateinlock()`）**：
  1. `svh.hackpid` (`int`)
  2. `currlev` (`int`：現在階層の番号)
  3. `save_savefile_name()`（`gs.SAVEF`、`SAVESIZE` バイト）
  4. `store_version(nhfp)`
  5. `store_plname_in_file(nhfp)`
  6. `savegamestate(nhfp)`
* **復旧時の処理（`src/files.c::recover_savefile()`）**：
  * `0lock` から `hpid`・`savelev`・`savename`・`indicator`・`file_cscount`・`cscbuf`・`version_data`・`tmpplbuf` を読み進めた後、新規セーブファイルに対して **復旧を実行しているバイナリ自身の `store_version(snhfp)` を書き出し**、続いて `tmpplbuf`・現在階層ファイル・`0lock` の残り（`savegamestate` 本体）をそのままバイトコピーしてセーブファイルを組み立てる。

---

## 4. NetHackJP 固有の非互換箇所と詳細分析

`upstream-base` と `main` の全ヘッダ（`include/` 95 ファイル）およびセーブ関連ソースを照合した結果、非互換要因は以下の 3 つに分類される。

### 4.1. バイナリ構造レベルの非互換：`PL_FSIZ` の拡張（32 → 64 バイト）

`include/global.h` で `PL_FSIZ` が本家の `32` から `64` へ拡張されている（日本語フルーツ名＋重複時プレフィックス「砂糖漬けの」15 バイトを格納するため）。

```c
/* 本家 (upstream-base) */
#define PL_FSIZ 32 /* fruit name */

/* NetHackJP (main) */
#define PL_FSIZ 64 /* fruit name */
```

#### 直接影響する 3 箇所

1. **`struct fruit` のサイズ（`include/objclass.h`）**：
   * `char fname[PL_FSIZ];` が 32 → 64 バイトに増加し、`sizeof(struct fruit)` が **+32 バイト**増加する。
   * `src/version.c` の `critical_sizes[]` に記録される `"struct fruit"` の 1 バイト値が本家より 32 大きくなる。
2. **`svp.pl_fruit` のサイズ（`include/decl.h`、`src/save.c`）**：
   * `savegamestate()` の `Sfo_char(nhfp, svp.pl_fruit, "gamestate-pl_fruit", sizeof svp.pl_fruit)` が 32 バイトではなく 64 バイトを書き出す。
3. **`savefruitchn()` / `loadfruitchn()`（`src/save.c`、`src/restore.c`、`src/bones.c`）**：
   * セーブファイル・bones ファイル・チェックポイントのすべてで、フルーツ 1 件あたり +32 バイト多く書き出される。

#### 現行の片方向マイグレーション（本家 → NetHackJP）の仕組み

NetHackJP には、本家形式（`PL_FSIZ=32`）および旧 NetHackJP 形式を読み込むための自動マイグレーションが実装されている。

* `include/hack.h`：`NHFILE` 構造体に `int fruit_struct_size;` と `int fruit_name_size;` を追加（メモリ上の管理項目のみ、ファイル非保存）。
* `src/version.c::compare_critical_bytes()`：`"struct fruit"` のサイズが `critical_sizes[i].ucsize - 32` と一致した場合にエラーとせず、`nhfp->fruit_struct_size` と `nhfp->fruit_name_size = 32` をセットして継続する。
* `src/restore.c::restgamestate()`：`nhfp->fruit_name_size == 32` のとき 32 バイトだけ読み込んで `svp.pl_fruit`（64 バイト）へコピーする。
* `src/restore.c::loadfruitchn()`：`nhfp->fruit_struct_size > 0 && < sizeof(struct fruit)` のとき旧サイズ分を読み込み、先頭 32 バイトを `fname`、オフセット 32 以降を `fid` として新 `struct fruit` へ変換する。

#### 他の構造体・検証値の一致確認結果

* `VERSION_NUMBER`、`VERSION_FEATURES`（Windows MSVC・Linux `linux-jp` とも本家デフォルトと同等）、`VERSION_SANITY1`（`NROFARTIFACTS`, `NUM_OBJECTS`, `NUMMONS`）は **完全一致**。
* `include/flag.h` の追加フィールド（`plname_from_os`, `wc_use_xim`, `msw_msg_cols` 等）はすべて非保存の `struct instance_flags`（`iflags`）にあり、保存対象の `struct flag`（`flags`）は **完全一致**。
* `include/global.h` の `QBUFSZ` 拡張（128 → 256）は一時変数 `multireasonbuf[QBUFSZ]` のみで **保存対象外**。
* `critical_sizes[]` に含まれるその他すべての構造体は **本家と完全一致**。

### 4.2. 文字列データ・UTF-8 に起因する意味的・表示的互換性

バイナリ互換が成立した場合でも、保存される文字列の内容に以下の差異がある。

| データ項目 | 保存内容（NetHackJP） | 本家での扱い・影響 |
| :--- | :--- | :--- |
| **内部識別キー**（`svk.killer.name`, `svp.pl_character`, `svd.dungeons[].dname`, アイテム/モンスター種別） | **英語のまま維持**（`AGENTS.md §1` 準拠） | 完全互換。表示時に動的翻訳される設計のため問題なし |
| **`svp.pl_fruit` / `gf.ffruit`** | デフォルトは英語 `"slime mold"`。ユーザーが日本語名を設定した場合や食料重複時は `"砂糖漬けの..."`（UTF-8）が保存される | 本家の非 UTF-8 環境では文字化け（クラッシュはしない） |
| **墓石の刻印（`HEADSTONE`）** | `src/end.c` で生成時に `jp_formatkiller_for_display()` により日本語 UTF-8 で刻印される | 本家では文字化けして表示される（クラッシュはしない） |
| **床の刻印（`struct engr`）** | ユーザー入力の日本語や日本語墓碑銘が UTF-8 で保存される | 同上 |
| **メッセージ履歴 / ゲームログ**（`msghistory` / `gamelog`） | プレイ中の日本語メッセージが UTF-8 で保存される | 上限長は本家と同一（`BUFSZ-1` = 255B / `BUFSZ*2-1` = 511B）のため読み込みエラーは起きないが、本家端末では文字化けし得る |
| **プレイヤー名・ペット名・命名**（`svp.plname`, `ONAME`, `MGIVENNAME`, `oc_uname`） | ユーザーが日本語を入力した場合は UTF-8 で保存される | 本家の `bones.c::sanitize_name()` は `c = *namebuf & 0177` で UTF-8 バイトを破壊し得る。また Windows 本家では UTF-8 プレイヤー名のセーブファイル名解決が ANSI API 依存で不一致になる場合がある |

### 4.3. 既知の実装上の注意点・潜在課題

1. **`loadfruitchn()` における `mread()` 直接呼び出し（`src/restore.c`）**：
   * 旧 32 バイト形式のマイグレーション経路では `Sfi_*` 抽象化を通さず `mread(nhfp->fd, oldbuf, rsize)` を直接呼び出し、さらに `oldbuf + 32` 固定オフセットで `fid` を取り出している。
   * 通常の構造体レベルバイナリ（`'h'`）では動作するが、フィールドレベル形式や `sfctool` 変換形式では構造が一致せず正常に読み込めないリスクがある。
2. **チェックポイント復旧（`src/files.c::recover_savefile()`）のクロス不整合**：
   * §3.3 の通り、`recover_savefile()` は `0lock` の元ヘッダ（`cscbuf`）を引き継がず、実行中バイナリの `store_version()` を書き出して本体ストリームをそのままコピーする。
   * 本家の `0lock`（32B）を NetHackJP で復旧すると「ヘッダは 64B、中身は 32B」の破損セーブファイルが生成され、自動マイグレーションも発動せず復元不能になる。逆方向も同様。

---

## 5. 関連するその他永続ファイルとの違い（補足）

セーブ・bones・チェックポイント以外の永続ファイルはテキストベースであり、バイナリ構造の非互換はない。

| ファイル | 形式 | NetHackJP での扱い | 本家との互換性 |
| :--- | :--- | :--- | :--- |
| **`record`**（ハイスコア） | テキスト | 内部死因キー（`svk.killer.name`）を英語のまま記録し、表示時に `jp_translate_killer_text_for_display()` で翻訳 | **互換あり**（日本語プレイヤー名のみ文字コード依存） |
| **`logfile` / `xlogfile`** | テキスト | 同上（本家フォーマット準拠） | **互換あり** |
| **`livelog`** | テキスト | `AGENTS.md §1` により出力文言を英語のまま維持 | **完全互換** |
| **`dumplog`** | テキスト | 日本語メッセージ・画面ダンプを UTF-8 で出力 | 人間可読なログ出力のためフォーマット互換の制約なし |

---

## 6. 将来の完全互換化に向けた論点メモ

将来的に **NetHack 本家 ↔ NetHackJP の双方向バイナリ互換**を実現する場合、以下の点が主な設計論点となる。

1. **`PL_FSIZ` の解決方針（二択のトレードオフ）**：
   * **案 A：`PL_FSIZ` を本家と同じ `32` に戻す**
     * 利点：バイナリ構造・`critical_sizes[]`・`sfstruct.c`・`recover_savefile()` が本家と完全一致し、上流追従コストが最小。
     * 課題：有効長が 31 バイト（全角約 10 文字）に縮小し、食料重複時のプレフィックス「砂糖漬けの」（15 バイト）を付けると残り 16 バイト（全角 5 文字）しか入らない。短いプレフィックス（例：「甘」「糖」等）への変更や仕様見直しが必要。
   * **案 B：メモリ上は `PL_FSIZ=64` を維持し、セーブ/bones 入出力時のみ本家互換の 32 バイト形式で読み書きする**
     * 利点：ゲーム中の日本語フルーツ名 63 バイト上限を維持できる。
     * 課題：`store_critical_bytes()` の `struct fruit` サイズ偽装、`Sfo_fruit` / `Sfi_fruit` および `svp.pl_fruit` 書き出し時の UTF-8 境界切り詰め、`sfstruct.c` / `sfctool` との整合性維持など、上流シリアライズ層への独自差分が増える。
2. **既存 NetHackJP（`PL_FSIZ=64`）セーブ / bones データの後方互換**：
   * 本家互換形式（32B）へ移行した際、これまでに NetHackJP で作成された 64B 形式のセーブ・bones を自動マイグレーション（`ucsize + 32` 検知 → UTF-8 境界で 31B に切り詰めて復元）で救済するか、バージョン境界として切り捨てるか。
3. **チェックポイント復旧（`recover_savefile()`）および `sfctool` 経路の整合性**：
   * `PL_FSIZ` が本家と一致すれば `recover_savefile()` のクロス不整合および `loadfruitchn()` の `mread()` 直呼び出し問題も同時に解消される。
4. **日本語文字列（墓石・名前等）の本家側表示**：
   * バイナリ互換と表示互換は別レイヤーとして整理し、本家側で読んだ際の文字化け（墓石・メッセージ履歴等）を許容するか、墓石の刻印タイミング（生成時は英語、表示時のみ翻訳）を見直すかも検討対象となる。
