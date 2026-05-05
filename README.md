# 日本人選手 ハイライト動画トラッカー

YouTube Data API v3 を使い、欧州5大リーグ＋その他欧州リーグでプレーする日本人サッカー選手のハイライト動画を一覧表示するシングルページアプリ。

## 使い方

### APIキーを毎回入力したくない場合（推奨）

```bash
cp config.example.js config.js
```

`config.js` を開いて `YOUR_API_KEY_HERE` を実際のキーに書き換える。`config.js` は `.gitignore` に含まれているのでコミットされません。

### 毎回入力する場合

1. `index.html` をブラウザで開く
2. [YouTube Data API v3 キー](#api-キーの取得)を入力
3. 検索期間（直近1日 / 3日 / 7日）を選択
4. 「検索」ボタンを押す

結果はリーグ別にフィルタリングできます。カードをクリックすると YouTube の動画ページに遷移します。

## 対象選手

三笘薫 / 遠藤航 / 冨安健洋 / 鎌田大地 / 久保建英 / 堂安律 / 板倉滉 / 中村敬斗 / 伊東純也 / 佐野海舟 / 鈴木唯人 / 前田大然

選手の追加・変更は `players.js` を編集してください。

## API キーの取得

1. [Google Cloud Console](https://console.cloud.google.com/) でプロジェクトを作成
2. 「APIとサービス」→「ライブラリ」から **YouTube Data API v3** を有効化
3. 「認証情報」→「APIキーを作成」でキーを発行
4. 必要に応じて HTTP リファラー制限を設定

> **クォータ**: 検索1回あたり100ユニット消費。12選手ぶん検索すると1,200ユニット。無料枠の上限は1日10,000ユニットなので通常の使用では問題ありません。

## 技術スタック

- バニラ HTML / CSS / JavaScript（外部ライブラリ・フレームワークなし）
- YouTube Data API v3（`search` エンドポイント）

## ファイル構成

```
yt-highlight-tracker/
├── index.html          # アプリ本体
├── players.js          # 対象選手リスト（編集はここ）
├── config.js           # APIキー（gitignore済み）
├── config.example.js   # config.js のテンプレート
└── .gitignore
```
