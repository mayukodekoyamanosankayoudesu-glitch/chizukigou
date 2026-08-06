# YouTube限定公開を活用したGoogleサイト作成手順（テンプレート）

このドキュメントは、32本の地図記号動画を別アカウントのYouTubeに「限定公開」でアップロードし、Googleサイトに集約するための手順書兼URL管理シートです。

---

## 1. YouTubeへの一括アップロード手順（動画アカウント側）

1. 動画ファイルがあるフォルダを開きます：
   `C:\Users\pc01\AppData\Local\Packages\Claude_pzs8sxrjxfjjc\LocalCache\Roaming\Claude\local-agent-mode-sessions\b981efdd-6020-4edb-b24a-d5c6c2cbb7ab\a3b3b2da-6013-4ae8-9545-b269dff52f0c\local_0ded27fd-8ecf-49b0-a992-bb3699e2842f\outputs`
2. アップロード先のYouTubeアカウントで [YouTube Studio](https://studio.youtube.com/) にログインします。
3. 右上の「作成」＞「動画をアップロード」をクリックし、上記フォルダ内の **32本の .mp4 ファイル** をすべて選択してドラッグ＆ドロップします。
4. アップロード設定の処理を行います：
   - **タイトル**：ファイル名から自動入力されますが、必要に応じて「地図記号：市役所」のように分かりやすく整えます。
   - **子ども向け設定**：「はい、子ども向けです」を選択します。
   - **公開設定**：必ず **「限定公開（Unlisted）」** を選択してください。（非公開にするとGoogleサイトで再生できなくなります）
5. アップロード完了後、YouTube Studioの「コンテンツ」一覧などから、各動画の共有用URLを取得し、以下のリストの `[ ]` の中に入力してください。

---

## 2. YouTube動画 URL管理シート（32本）

YouTubeへのアップロード完了後、取得したURLを以下の `[ ]` に貼り付けてください。
すべて貼り付けた後、このファイルを保存して私（AI）に教えていただければ、**Googleサイトにそのままコピー＆ペーストして使える「動画埋め込みURL付きの貼り付け原稿」を自動で作成します**。

### ■ 1. 役所・公共のしせつ（7本）
- [ ] 市役所 ◎ (`shiyakusho_chizukigou.mp4`)
  - URL: [ ]
- [ ] 町村役場 〇 (`chousonyakuba_chizukigou.mp4`)
  - URL: [ ]
- [ ] 裁判所 (`saibansho_chizukigou.mp4`)
  - URL: [ ]
- [ ] 税務署 (`zeimusho_chizukigou.mp4`)
  - URL: [ ]
- [ ] 保健所 (`hokensho_chizukigou.mp4`)
  - URL: [ ]
- [ ] 病院 (`byouin_chizukigou.mp4`)
  - URL: [ ]
- [ ] 郵便局 〒 (`yubinkyoku_chizukigou.mp4`)
  - URL: [ ]

### ■ 2. 安全をまもるしせつ（4本）
- [ ] 交番 ✕ (`kouban_chizukigou.mp4`)
  - URL: [ ]
- [ ] 警察署 ⊗ (`keisatsusho_chizukigou.mp4`)
  - URL: [ ]
- [ ] 消防署 Y (`shoubousho_chizukigou.mp4`)
  - URL: [ ]
- [ ] 消防署（江戸→現代） (`shoubousho_edo_kara_gendai.mp4`)
  - URL: [ ]

### ■ 3. 学校・文化のしせつ（5本）
- [ ] 小・中学校 文 (`shochugakkou_chizukigou.mp4`)
  - URL: [ ]
- [ ] 高等学校 (`koukou_chizukigou.mp4`)
  - URL: [ ]
- [ ] 図書館 (`toshokan_chizukigou.mp4`)
  - URL: [ ]
- [ ] 博物館・美術館 (`hakubutsukan_chizukigou.mp4`)
  - URL: [ ]
- [ ] 老人ホーム (`roujinhome_chizukigou.mp4`)
  - URL: [ ]

### ■ 4. 神社・寺院（2本）
- [ ] 神社 (`jinja_chizukigou.mp4`)
  - URL: [ ]
- [ ] 寺院 卍 (`jiin_chizukigou.mp4`)
  - URL: [ ]

### ■ 5. 農地・樹林（6本）
- [ ] 田 (`ta_chizukigou.mp4`)
  - URL: [ ]
- [ ] 畑 (`hatake_chizukigou.mp4`)
  - URL: [ ]
- [ ] 果樹園 (`kajuen_chizukigou.mp4`)
  - URL: [ ]
- [ ] 茶畑 (`chabatake_chizukigou.mp4`)
  - URL: [ ]
- [ ] 広葉樹林 (`kouyoujurin_chizukigou.mp4`)
  - URL: [ ]
- [ ] 針葉樹林 (`shinyoujurin_chizukigou.mp4`)
  - URL: [ ]

### ■ 6. 地形・自然・その他（8本）
- [ ] 灯台 (`toudai_chizukigou.mp4`)
  - URL: [ ]
- [ ] 港 (`minato_chizukigou.mp4`)
  - URL: [ ]
- [ ] 温泉 (`onsen_chizukigou.mp4`)
  - URL: [ ]
- [ ] 風車 (`fusha_chizukigou.mp4`)
  - URL: [ ]
- [ ] 発電所 (`hatsudensho_chizukigou.mp4`)
  - URL: [ ]
- [ ] 城跡 (`shiroato_chizukigou.mp4`)
  - URL: [ ]
- [ ] 三角点 (`sankakuten_chizukigou.mp4`)
  - URL: [ ]
- [ ] 自然災害伝承碑 (`shizensaigaidenshouhi_chizukigou.mp4`)
  - URL: [ ]

---

## 3. Googleサイトでの作業手順（サイトアカウント側での作業）

YouTubeへのアップロードとURL収集が終わったら、Googleサイト側で以下の手順で構築します。

1. **Googleサイトの新規作成**
   - Googleサイト作成用のアカウントで [sites.google.com](https://sites.google.com) にアクセスし、「空白」から新規作成します。
   - サイト名とバナータイトルを **「地図記号のたんけん」** に設定します。
2. **目次の追加**
   - 右側の「挿入」タブから「目次」を選択して上部に配置します（見出しを追加すると自動で目次化されます）。
3. **動画と説明の配置**
   - 「テキストボックス」を挿入し、各分野の見出し（例：「■ 1. 役所・公共のしせつ」）を **「見出し」スタイル** で作成します。
   - 「挿入」タブの「レイアウト（2列など）」を使用し、左側に動画、右側にその記号の「キャプション（おぼえ方）」を配置する構成がおすすめです。
   - 動画部分は、**「挿入」＞「YouTube」** を選択し、上記で取得した各動画のURLを入力して埋め込みます。
