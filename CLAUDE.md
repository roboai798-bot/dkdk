# CLAUDE.md

## ファイル編集時のバックアップルール（必須）

ゲームHTMLファイルを修正・上書きする前は、**必ずタイトルごとのバックアップフォルダにコピーを保存し、バックアップ作成が完了してから本体を修正すること。**

### 対象
- このフォルダ内の既存ゲームHTMLファイル（`bomberman3d.html`、`cyberhunter3d.html`、`ironape3d.html`、`okuscroll3d.html` など）
- **今後このフォルダに新規作成されるすべてのゲームHTMLファイル**（作成後に修正・上書きする時点から本ルールを適用する）
- 修正・上書き・置換するすべての操作（Edit／Write／スクリプトによる書き換えを含む）
- ゲーム以外の既存ファイル（`index.html`、`CLAUDE.md` など）を指示により修正する場合も同じ形式でバックアップを取る

### 保存先とファイル名
- 保存先：`backup/<拡張子を除いたファイル名>/`（タイトルごとにフォルダを分けて管理）
  - 例：`bomberman3d.html` → `backup/bomberman3d/`、新作 `新作名.html` → `backup/新作名/`
- フォルダが存在しない場合は自動で作成する
- ファイル名：`元のファイル名_YYYYMMDD_HHMM.拡張子`
  - 例：`bomberman3d.html` → `backup/bomberman3d/bomberman3d_20261124_2215.html`
- 同じ分に複数回バックアップする場合は上書きせず、末尾に `_2` などを付けて別名で保存する
- 1回の作業で同じファイルを何度も編集する場合は、最初の編集の直前に1回バックアップを取ればよい
- 新規作成するファイル（既存ファイルが無い場合）は作成時のバックアップ不要
- `backup/` 内のファイルは編集・削除しない（過去に `backup/` 直下へ保存したファイルもそのまま残す）

### 編集対象の制限
- 修正対象として明示されたファイル以外の既存HTMLファイルや `index.html` は、明示的な指示がない限り**絶対に編集・上書き・削除しない**
  - 例外：下記「複数世代バージョン管理・ランチャー連携ルール」に従い、修正したゲームの `index.html` 内データ（`versions` プロパティ等）へ連番バージョンを追記することは許可する（追記前に `index.html` のバックアップも取る）

## 複数世代バージョン管理・ランチャー連携ルール（必須）

既存のゲームHTMLファイル（例：`okuscroll3d.html`）を修正・アップデートする際は、必ず以下の手順を厳守すること。

### 手順
1. まず `backup/<拡張子を除いたファイル名>/` に日時付きバックアップを保存する（上記バックアップルールに従う）。
2. ルートディレクトリにある既存の `<拡張子を除いたファイル名>_v1.html`、`_v2.html`、`_v3.html`... の連番を確認し、まだ存在しない最小の連番（例：`_v1.html` があれば次は `_v2.html`）で、**修正直前の `<ゲーム名>.html`** をコピーして公開用アーカイブとして残す。
   - 例：`okuscroll3d.html` を修正 → `okuscroll3d_v1.html` が既にあれば、修正前の `okuscroll3d.html` を `okuscroll3d_v2.html` としてコピー
   - 作成済みの `_vN.html` は公開用アーカイブなので、以後編集・上書き・削除しない
3. 修正後の最新版は、元の `<ゲーム名>.html`（例：`okuscroll3d.html`）に上書き保存する（常に `<ゲーム名>.html` が最新版となるようにする）。

### index.html（ランチャー）との連携
- `index.html` は、各ゲームのデータ配列（`versions` プロパティ等）に連番バージョンを追記するだけで、カードをタップ／クリックした際に「最新版（現行）」および「過去の全バージョン（v3, v2, v1... 新しい順）」のプレイボタンが展開表示され、どの世代でもワンタップで起動できる構造を維持すること。
- この構造がまだ `index.html` に無い場合は、最初にバージョンを追加する作業の際に実装する（`versions` が空・未定義のゲームは従来どおり直接起動できるようにする）。

### 作業完了後
- `git status` で関係ないファイルが変更されていないか確認し、`git add`、`git commit`、`git push origin main` まで一貫して実行すること。

### アーカイブ手順の例（PowerShell）

```powershell
$f = "okuscroll3d.html"; $n = [IO.Path]::GetFileNameWithoutExtension($f); $i = 1; while (Test-Path "${n}_v$i.html") { $i++ }; Copy-Item $f "${n}_v$i.html"
```

### アーカイブ手順の例（Bash）

```bash
f=okuscroll3d.html; n="${f%.*}"; i=1; while [ -e "${n}_v$i.html" ]; do i=$((i+1)); done; cp "$f" "${n}_v$i.html"
```

### バックアップ手順の例（PowerShell）

```powershell
$f = "bomberman3d.html"; $n = [IO.Path]::GetFileNameWithoutExtension($f); New-Item -ItemType Directory -Force "backup/$n" | Out-Null; $ts = Get-Date -Format "yyyyMMdd_HHmm"; Copy-Item $f "backup/$n/${n}_$ts.html"
```

### バックアップ手順の例（Bash）

```bash
f=bomberman3d.html; n="${f%.*}"; mkdir -p "backup/$n" && cp "$f" "backup/$n/${n}_$(date +%Y%m%d_%H%M).html"
```

## 修正後の GitHub への commit / push（必須）

コードやファイルを修正したら、作業の区切りごとに **必ず git で commit し、GitHub（`origin` = https://github.com/roboai798-bot/dkdk.git の `main`）へ push すること。**

- タイミング：ユーザーから依頼された修正が完了し、動作確認まで終わった時点で毎回行う（確認を求めずに実行してよい）
- 対象：変更したファイルと、バックアップルールで作成した `backup/` 内のファイルも含めてコミットする
- コミットメッセージ：何を変えたかが分かる日本語または英語の短い要約にする
- 除外：`.gitignore` の対象（`.claude/settings.local.json` など）や、秘密情報を含むファイルはコミットしない
- push に失敗した場合（認証切れ・リモートとの競合など）は、強制 push（`--force`）はせず、原因をユーザーに報告する

### 手順の例

```bash
git add -A && git commit -m "変更内容の要約" && git push origin main
```

## フリー素材・アセット活用ルール

- ゲームのクオリティ（BGM、効果音、ボイス、キャラクター・背景画像・テクスチャ等）を高める目的であれば、フリー素材を自由に使用してよい。
- 使用する素材は必ず「商用利用可・改変可・クレジット表記不要（CC0やパブリックドメイン等）」の安全なライセンスのものを選定すること。
- 外部URLへの直リンクはリンク切れリスクがあるため禁止とし、必ずリポジトリ内の `assets/<ゲーム名>/` フォルダにローカル保存して相対パスで読み込むこと。
- 素材の取得が難しい場合や読み込み失敗時に備え、Web Audio API やプログラム描画によるフォールバックを実装し、単体でも確実に動作する状態を維持すること。
- 作業完了後は `git status` を確認し、`git add`、`git commit`、`git push origin main` まで一貫して実行すること。

## スマホ傾き（ジャイロ）操作・センサー実装ルール

- スマートフォンの傾き操作（ハンドル・ステアリング等）を実装する際は、HTTPS環境を前提に `DeviceOrientationEvent` を使用し、画面の向き（縦持ち／横持ち／回転角度）に応じた軸補正とデッドゾーン・感度調整を組み込むこと。
- 持ち方によるズレを防ぐため、現在角度を中立（0）に設定する「キャリブレーション（基準リセット）」ボタンを設けること。
- iOS等で `DeviceOrientationEvent.requestPermission` が必要な環境や、センサーが無効／未許可の端末でもプレイ不能にならないよう、タッチ操作（左右ボタン／ドラッグ・スワイプ）およびPC操作（キーボード／マウス）を併用・切替可能に実装し、センサー状態がわかる表示を添えること。
- 作業完了後は `git status` を確認し、`git add`、`git commit`、`git push origin main` まで一貫して実行すること。
