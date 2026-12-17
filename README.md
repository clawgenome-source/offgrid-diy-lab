# 補助金＆DIYオフグリッド要塞化ラボ

東京23区西部のJR中央線沿線・駅徒歩10分圏内の住宅地で、コンクリート陸屋根自宅（元パン屋・冷蔵庫3台・冷凍庫1台・オール電化）を、補助金とDIYでオフグリッド要塞化する実録ブログ（Astro製）。

- **太陽光**: ハンファ 33.1kW（初期9.6kW＋DR追加23.5kW）
- **蓄電池**: ニチコン 15.8kWh ＋ 日産リーフ再生電池 16kWh ＝ 31.8kWh
- **水**: 自力掘削井戸 12m（単管溶接ケーシング） ＋ RO逆浸透膜（PFAS除去99%超）
- **熱**: 真空管式太陽熱集熱器 30管 2.4㎡ ＋ 200Lタンク
- **ガス**: アリエクスプレス製バイオガス発酵槽 1000L（生ゴミ→メタン）
- **実質負担**: 約265万円（補助金810万円含む総額1005万円）

## プロジェクト構成

```text
/
├── public/                      # favicon.svg, og-image.svg などの静的アセット
├── src/
│   ├── components/              # Header, Footer, ArticleCard, BlogFeedCard, BlogSidebar, EnvBadges
│   ├── content/articles/        # 検証ログ記事（Markdown・Astro Content Collections）
│   ├── content.config.ts        # コンテンツコレクション スキーマ定義（4カテゴリ対応）
│   ├── layouts/                 # Layout.astro, BlogPostLayout.astro
│   ├── pages/                   # index.astro, about/index.astro, articles/
│   └── styles/                  # global.css（CSS Variables設計・緑×アンバー×レッドテーマ）
├── prompt.txt                   # 仕様書・要件定義書
└── astro.config.mjs             # 設定
```

## 開発・ビルドコマンド

```bash
npm run dev     # 開発サーバー起動 (バックグラウンド推奨)
npm run build   # 本番ビルド (./dist/ へ出力)
npm run preview # ビルド結果のローカルプレビュー
```

### 開発サーバー（バックグラウンドモード推奨）

```bash
# 起動
astro dev --background --host 0.0.0.0 --port 4327

# ステータス確認
astro dev status

# ログ確認
astro dev logs

# 停止
astro dev stop
```

## 新規記事の追加方法

`src/content/articles/<slug>.md` を作成し、フロントマターに以下を記述すると、トップページ・記事一覧・個別ページ・関連記事に自動で反映されます。

- `episode`: 連載回数（数値）
- `title`: 記事タイトル
- `shortTitle`: 短縮タイトル（パンくず・カード用）
- `description`: 記事説明（メタディスクリプション・カード用）
- `category`: 4カテゴリから選択（`solar-subsidy` | `battery-diy` | `water-gas-diy` | `blackout-prep`）
- `categoryLabel`: 表示用カテゴリ名
- `publishedDate`: 公開日 (YYYY-MM-DD)
- `updatedDate`: 更新日 (YYYY-MM-DD)
- `readTime`: 読了目安（例: "18分"）
- `featured`: メイン記事フラグ（true/false）
- `specs`: 仕様オブジェクト（`location`, `building`, `equipment`, `totalCost`, `subsidyAmount`, `selfPay`, `keySpecs[]`）
- `tags`: タグ配列
- `summaryPoints`: 要点配列
- `disclaimer`: 免責事項（任意）

## カテゴリ設計

1. **solar-subsidy** (太陽光・補助金): メインシステム、DR追加、補助金申請ノウハウ
2. **battery-diy** (蓄電池・自作電気): リーフ再生電池、バックアップシステム、電気工事士依頼
3. **water-gas-diy** (水・ガス自給): 井戸掘り、RO浄水、バイオガス、真空管太陽熱
4. **blackout-prep** (停電対策・レジリエンス): 発電機、複合的な非常時運用、要塞化総合

## 法令順守・免責事項

- 電気工事は**必ず第二種電気工事士以上の資格保有者に依頼**済み
- 井戸掘りは自治体への届出・水質検査（水道法51項目）実施済み
- 補助金申請は年度・自治体により要件変動するため最新公式情報で確認
- 記事内の金額・スペックは実施時点の実測値
- **具体的な市区町村名・駅名は一切出さない**（「東京23区西部のJR中央線沿線・駅徒歩10分圏内の住宅地」で統一）