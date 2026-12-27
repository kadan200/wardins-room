# The Regrettably Late Nights of Wardin

ダスクミア（DUSKMERE）にある、ワーディンの丸い部屋。イラストの質感を残したまま動かす、2Dのシネマグラフです。

## 構成
- `index.html` — サイト本体（単一HTML・外部ビルド不要）
- `images/` — 部屋（`day` / `night`）、外の風景（`out_day` / `out_night`）、部屋の輪郭（`mask`）、場面ごとの切り抜き、温室（`gh`で始まるもの）、共有用画像（`og.jpg`）
- `audio/` — 音楽「Midnight Warren」（Kadan）。音符のボタンを押した時だけ読み込む
- `fonts/` — EB Garamond（SIL Open Font License、`OFL.txt` に全文）

## 場面
Breakfast / Books / Tea / Writing / Croquet / Botany / Up late / Sleep。Botanyだけは丸い部屋ではなく温室で、今のところ昼だけの場所です。右下のトグルで昼夜が切り替わります。
開いた時刻が6時〜10時なら朝食、18時〜6時なら夜、23時〜6時なら眠っているところから始まります。

## 手元で見る
画像を読み込むため、`index.html` を直接開くと動きません。このフォルダで次を実行し、`http://localhost:8000` を開きます。

    python3 -m http.server 8000

## GitHub Pagesでの公開
**Settings → Pages → Build and deployment** で、Sourceを `Deploy from a branch`、Branchを `main` / `/ (root)` にします。

## 権利
イラストとキャラクター（ワーディン、靴下ブラウニー）は mosslet / かだん の作品です。
