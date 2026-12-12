# 訪問情報（houmon-info）モジュール構成（2026-12-11 合意）

姉妹アプリ（nursing-record-tool）からは、色の変数・`.chip`・`.btn`・下部バー・`toast`・`copyOne`・2 回押しクリアの作りだけを借りる。Google Fonts の読み込みは持ち込まない。

## 1. ファイル

| ファイル | 役割 |
|---|---|
| `index.html` | 画面・CSS・JS をまとめた 1 ファイル。CSP は `<meta http-equiv>` |
| `sw.js` | オフライン起動用。先にキャッシュし、キャッシュを優先して返す |
| `manifest.webmanifest` | name/short_name「訪問情報」、start_url と scope は `./`、standalone |
| `icon-180.png` / `icon-192.png` / `icon-512.png` | 自作のアイコン。180 は apple-touch-icon |
| `README.md` | 更新の反映方法と、ホーム画面版と Safari 版で保存が別になることを書く |

### CSP
`default-src 'none'; script-src 'sha256-…'; style-src 'unsafe-inline'; img-src 'self'; manifest-src 'self'; worker-src 'self'; connect-src 'none'; form-action 'none'; base-uri 'none'`
- スクリプトはハッシュで許可する。JS を直すたびにハッシュを計算し直す（`openssl dgst -sha256 -binary | base64`）。
- HTML 内の `onclick` などは使えない。イベントは `addEventListener` で受ける。
- 外部へのリンクは置かない。

### Service Worker
- `register('./sw.js')` で登録する。範囲は `/houmon-info/`。キャッシュするファイルは相対パスで書く。
- キャッシュ名は `houmon-info-<版>`。古いキャッシュは `houmon-info-` で始まるものだけを消す。保存場所が看護記録ツールと共有されているため。
- 版番号は index.html の表示と sw.js の `VERSION` の両方で一緒に上げる。
- 新しい版は `cache:'reload'` で取り込む。`skipWaiting` と `clients.claim` を使う。画面の自動再読込はしない。
- 同じドメインの GET にだけ答える。

## 2. 保存データ

キーは `houmon-info:record` の 1 つ。
```
{ schema: 1,
  fields: { address, contact, parking, visitTime, preContact, stay },
  blocks: { patient:[…], todo:[…], medicine:[…], caution:[…], prep:[…] } }
```
- 見出しの文言と順番は定数 `LINE_FIELDS` と `BLOCKS` に持つ。保存日時は持たない。
- 複数件にするときは schema 2 にする。古い形からの変換は `normalizeRecord` の 1 か所でする。

## 3. 関数

**定数**: `VERSION`, `STORAGE_KEY`, `SCHEMA_VERSION`, `LINE_FIELDS`, `BLOCKS`

**純粋関数**
- `createEmptyRecord()`: 初期の 1 件（やること 3 行、ほかは 1 行）(T2/T4)
- `normalizeRecord(raw)`: 中身を確かめ、今の形に直す。壊れていれば空の 1 件にする (T4)
- `setLineField` / `setBlockRow` / `insertBlockRow` / `removeBlockRow`: 書き換えた新しい 1 件を返す。最後の 1 行は消さない (T2)
- `applyHelperValue(current, text)`: 入力補助ボタンを押したあとの値 (T2)
- `toSingleLine(s)` / `stripLeadingBullet(s)`: 出力用に整える (T3)
- `buildOutputText(rec)`: テンプレートの文章を作る。末尾に改行は付けない (T3)
- `listMissingLabels(rec)` / `formatMissingSummary(labels)`: 未入力の一覧 (T3)

**入出力**
- `loadRecord` / `saveRecord` / `removeRecord`: localStorage を読み書きする (T4)
- `copyText(text, fallbackEl)`: clipboard API を使い、だめなら execCommand で写す (T3)

**画面**
- `renderForm(rec)`: 行の数が変わったときだけ作り直す (T2)
- `focusRow` / `autoGrow`: 入力位置を移す・欄の高さを中身に合わせる。1 行欄も textarea にする (T2)
- `renderOutputStatus` / `showToast` / `showSaveError`: 表示を更新する (T3/T4)
- `armTwoTap(btn, …, onConfirm)`: 2 回押しの仕組み (T4)

**司令塔**
- `main()`: 読み込み → 画面を作る → イベントを受ける準備 → SW の登録 (T1/T2)
- `commit(nextRec, {rerender})`: 状態を変える唯一の入口。保存とプレビューの更新もここでする (T2–T4)
- `onFormInput` / `onFormKeydown` / `onFormClick`: 入力欄の親要素 1 か所で受ける。Enter では `isComposing` と keyCode 229 を除く。1 行欄で Enter を押したら次の欄へ移る (T2)
- `handleCopy()` / `handleClearConfirmed()` / `registerServiceWorker()`

## 4. 決定（2026-12-11）
1. 未入力の一覧では、長い見出しを短い名前で出す。「薬届/薬セットの有無/方法」→「薬」、「事前準備の有無/訪問前に草加事務所に行く必要があるか等」→「事前準備」。
2. 入力補助ボタンは欄の中身を置き換え、入力位置を末尾に置く。

## 5. 項目の設定（SPEC_settings.md）の追加（2026-12-11 合意・実装済み）

### 保存の形
キー `houmon-info:template`（設定を変えていなければ無い）:
```
{ schema: 1,
  lines:  [ { id, label, helpers:[…] }, … ],   // 1 行の項目（空行の上）
  blocks: [ { id, title }, … ] }               // 【】の項目（空行の下）
```
- 初期設定は今の `LINE_FIELDS` / `BLOCKS` から作る。初期の 11 項目の ID はそのまま。新しい ID は `n` ＋時刻と乱数（36 進）。
- 入力（`houmon-info:record`）の形は変えない。`fields` / `blocks` を項目の ID で引く。設定に無い ID の入力は捨てる（削除＝入力も消える）。
- 【】の初期行数は `todo` だけ 3、他は 1（定数 `INITIAL_ROWS`）。

### 関数の追加・変更
**純粋関数**
- `createDefaultTemplate()` — 初期設定（S1）
- `normalizeTemplate(raw)` — 確かめて直す。壊れていれば `{ tpl: 初期設定, broken: true }`（S1）
- `syncRecord(rec, tpl)` — 入力を設定に合わせる。消えた ID は捨て、新しい ID は空で足す（S1）
- `createEmptyRecord(tpl)` / `normalizeRecord(raw, tpl)` / `buildOutputText(rec, tpl)` / `listMissingLabels(rec, tpl)` — 設定を引数に取るよう変更（S1）
- `shortLabel(block)` — 未入力の一覧の名前。`medicine` / `prep` が初期の名前のままなら「薬」「事前準備」（S1）
- `renameItem` / `addItem` / `removeItem` / `moveItem(tpl, kind, id, ±1)` — 新しい設定を返す。最後の 1 つは消さない（S2・S3）
- `setHelper` / `addHelper` / `removeHelper` — 入力補助ボタンの値（S2）

**入出力**: `loadTemplate` / `saveTemplate` / `removeTemplate`（S1・S4）

**画面**
- `renderForm(rec, tpl)` — 設定から作る（S1）
- `renderSettings(tpl)` — 設定画面を作る（S2）
- `showView('input' | 'settings')` — 画面とバーを切り替える。PC では右の文章を出したまま（S2）

**司令塔**
- `commitTemplate(nextTpl, opts)` — 設定を変える唯一の入口。保存し、`syncRecord` した入力で `commit` を呼ぶ（S2）
- `onSettingsInput` / `onSettingsFocusOut` / `onSettingsClick` — 設定画面の親 1 か所で受ける。名前を空にして離れたら直前の名前に戻す。ボタンの値を空にして離れたらそのボタンを消す（S2・S3）
- 削除と初期設定に戻すは今の `armTwoTap` を使う。削除の 1 回目の文言は、入力があれば「入力も消えます。もう一度押すと削除」（S3・S4）

## 6. v2（2026-12-13）
項目は 1 種類（`{ id, label, helpers, bullet }`）、設定は `{ schema: 2, title, items }`、入力は `{ schema: 2, items: { id: [行…] } }`。旧 schema 1 の設定は初期設定に置き換え、旧入力は同じ ID を引き継ぐ（`normalizeRecord`）。関数名は 5 章から kind 引数を外したもの＋ `setTitle` / `setBullet` / `splitRow`。出力の決まりは SPEC_settings.md の変更履歴 v2。設定の `title` は 2026-12-13d で廃止（保存済みでも無視）。
