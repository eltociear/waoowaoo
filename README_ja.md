<p align="center">
  <img src="public/banner.png" alt="waoowaoo" width="600">
</p>

<h1 align="center">waoowaoo AI Video Studio</h1>

<p align="center">
  AI搭載のショートドラマ・コミック動画制作ツール — 小説テキストからストーリーボード、キャラクター、シーンを自動生成し、完成動画に組み立てます。
</p>

<p align="center">
  <a href="README.md">中文文档</a> · <a href="README_en.md">English</a> · <a href="https://www.waoowaoo.com/">ウェイトリストに参加</a> · <a href="https://github.com/saturndec/waoowaoo/issues">バグ報告</a>
</p>

> [!IMPORTANT]
> **ベータ版のお知らせ**: 本プロジェクトは現在アーリーベータ段階です。個人開発のため、バグや不完全な部分がある可能性があります。頻繁にアップデートを行っておりますので、ぜひご注目ください！大規模なロードマップの実装に取り組んでおり、業界トップクラスのソリューションを目指しています。フィードバックや機能リクエストを歓迎します！

---

## ✨ 機能

- 🎬 **AI脚本解析** — 小説を解析し、キャラクター・シーン・プロットを自動抽出
- 🎨 **キャラクター＆シーン生成** — 一貫性のあるAI生成キャラクターおよびシーン画像
- 📽️ **ストーリーボード動画** — ショットを自動生成し、完成動画に合成
- 🎙️ **AIナレーション** — マルチキャラクター音声合成
- 🌐 **バイリンガルUI** — 中国語／英語、右上で切り替え可能

---

## 🚀 クイックスタート

**前提条件**: [Docker Desktop](https://docs.docker.com/get-docker/) をインストールしてください

### 方法1: ビルド済みイメージを取得（最も簡単）

リポジトリのクローンは不要です。ダウンロードして実行するだけ：

```bash
# docker-compose.yml をダウンロード
curl -O https://raw.githubusercontent.com/saturndec/waoowaoo/main/docker-compose.yml

# 全サービスを起動
docker compose up -d
```

> ⚠️ ベータ版のため、バージョン間でデータベースの互換性がありません。アップグレード時は、まず古いデータを削除してください：

```bash
docker compose down -v
docker rmi ghcr.io/saturndec/waoowaoo:latest
curl -O https://raw.githubusercontent.com/saturndec/waoowaoo/main/docker-compose.yml
docker compose up -d
```

> 起動後は、キャッシュによる問題を避けるため、**ブラウザキャッシュをクリア**してから再度ログインしてください。

### 方法2: クローン＆Dockerビルド（フルコントロール）

```bash
git clone https://github.com/saturndec/waoowaoo.git
cd waoowaoo
docker compose up -d
```

アップデート方法：
```bash
git pull
docker compose down && docker compose up -d --build
```

### 方法3: ローカル開発（開発者向け）

```bash
git clone https://github.com/saturndec/waoowaoo.git
cd waoowaoo

# 環境設定ファイルをコピー（npm install の前に実行が必要）
cp .env.example .env
# ⚠️ .env を編集し、AI APIキーを入力してください（NEXTAUTH_URL はデフォルトで http://localhost:3000 のため変更不要）

npm install

# インフラのみ起動
docker compose up mysql redis minio -d

# データベースマイグレーションを実行
npx prisma db push

# 開発サーバーを起動
npm run dev
```

---

[http://localhost:13000](http://localhost:13000)（方法1・2）または [http://localhost:3000](http://localhost:3000)（方法3）にアクセスして開始しましょう！

> データベースは初回起動時に自動初期化されます — 追加設定は不要です。

> [!TIP]
> **動作が遅い場合**: HTTPモードではブラウザの接続数が制限される場合があります。[Caddy](https://caddyserver.com/docs/install) をインストールしてHTTPSを利用してください：
> ```bash
> caddy run --config Caddyfile
> ```
> その後 [https://localhost:1443](https://localhost:1443) にアクセスしてください

---

## 🔧 API設定

起動後、**設定**画面からAIサービスのAPIキーを設定してください。組み込みのガイドが用意されています。

> 💡 **注意**: 現在、公式プロバイダーのAPIのみ推奨しています。サードパーティの互換フォーマット（OpenAI Compatible）は完全にはサポートされておらず、今後のリリースで改善予定です。

---

## 📦 技術スタック

- **フレームワーク**: Next.js 15 + React 19
- **データベース**: MySQL + Prisma ORM
- **キュー**: Redis + BullMQ
- **スタイリング**: Tailwind CSS v4
- **認証**: NextAuth.js

---

## 📦 プレビュー

![4f7b913264f7f26438c12560340e958c67fa833a](https://github.com/user-attachments/assets/fa0e9c57-9ea0-4df3-893e-b76c4c9d304b)
![67509361cbe6809d2496a550de5733b9f99a9702](https://github.com/user-attachments/assets/f2fb6a64-5ba8-4896-a064-be0ded213e42)
![466e13c8fd1fc799d8f588c367ebfa24e1e99bf7](https://github.com/user-attachments/assets/09bbff39-e535-4c67-80a9-69421c3b05ee)
![c067c197c20b0f1de456357c49cdf0b0973c9b31](https://github.com/user-attachments/assets/688e3147-6e95-43b0-b9e7-dd9af40db8a0)

---

## 🤝 コントリビューション

本プロジェクトはコアチームによってメンテナンスされています。以下の方法でコントリビューションいただけます：

- 🐛 [Issues](https://github.com/saturndec/waoowaoo/issues) でバグを報告
- 💡 [Issues](https://github.com/saturndec/waoowaoo/issues) で機能を提案
- 🔧 参考としてプルリクエストを送信 — すべてのPRをアイデアとして丁寧にレビューしますが、外部PRを直接マージするのではなく、チーム内部で修正を実装します

---

**Made with ❤️ by waoowaoo team**

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=saturndec/waoowaoo&type=date&legend=top-left)](https://www.star-history.com/#saturndec/waoowaoo&type=date&legend=top-left)
