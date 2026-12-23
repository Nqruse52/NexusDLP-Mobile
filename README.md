日本語 | [English](README.en.md) | [简体中文](README.zh.md)

# NexusDLP-Mobile

iOS アプリ（`NexusDLP`）と Windows 常駐サーバー（`NexusDLP-Server`）で構成される、リモートメディアダウンローダーです。

> 本リポジトリは配布専用です。ソースコードは非公開のため、各バージョンの配布ファイル（`.zip` / `.ipa`）は [Releases](https://github.com/Nqruse52/NexusDLP-Mobile/releases) から取得してください。

## 概要

iPhone / iPad から URL とダウンロード設定を送信し、Windows PC 上の `dlp-engine.exe` で動画・画像・音楽を取得・後処理して、iOS へ返送または PC 側へ保存します。Windows サーバーは絶対パスに依存しないポータブル構成です。

## 主な機能

- **3 つのダウンロードモードに対応**
  - **yt-dlp（動画）**: 画質・形式に応じた取得とタグ・カバー処理
  - **gallery-dl（画像・ギャラリー）**: サイト別処理、メタデータ埋め込み、作品単位の無圧縮 `.cbz` 梱包（単体 CBZ はそのまま配信、複数成果物は ZIP で配信）
  - **ms-dlp（音楽）**: 出力形式（m4a / mp3 / flac / opus）、ジャケット加工、正方形カバー保持、音量均一化、歌詞自動埋め込み
- **Cookie 管理**: サーバー側の `cookies/` フォルダにあるドメイン別 Cookie ファイルを使用可能（ホーム画面のトグルで ON/OFF、既定 OFF）
- **タイトル・メタデータ言語設定**: 日本語（`ja`）/ 英語（`en`）/ 自動（`auto`）などを指定可能
- **PC ファイル削除連携**: 完了ジョブのメニューから履歴削除または PC 側ファイルの削除（ゴミ箱移動 / 完全削除）に対応
- **Windows 常駐 GUI & トレイ対応**: GUI・タスクトレイから状態確認や `cookies/` フォルダ起動が可能

## 配布ファイルの内容

Releases では以下を配布しています。

- **`NexusDLP-Mobile-V<バージョン>.zip`**（iOS アプリ＋Windows サーバー統合パッケージ）
  - `NexusDLP-V<バージョン>.ipa`
  - `NexusDLP-Server.exe`
  - `config.example.toml`
  - `bin/dlp-engine.exe`
  - `cookies/`（ドメイン別 Cookie 配置用フォルダ）
- **`NexusDLP-V<バージョン>.ipa`**（iOS アプリ単体）

## 導入手順

### Windows サーバー側

1. [Releases](https://github.com/Nqruse52/NexusDLP-Mobile/releases) から `NexusDLP-Mobile-V*.zip` をダウンロードし、任意のフォルダに展開します。
2. `config.example.toml` を `config.toml` にコピーし、必要に応じて認証トークンやポート等を編集します。
3. `bin/` に `yt-dlp.exe` / `gallery-dl.exe` / `ffmpeg.exe` / `ffprobe.exe` / `exiftool.exe` など必要な外部ツールを配置します。
4. `NexusDLP-Server.exe` を起動します。

### iOS アプリ側

1. `NexusDLP-V*.ipa` は**未署名**です。ご自身の環境で署名・サイドロード（AltStore / SideStore / Sideloadly 等）してインストールしてください。
2. アプリの設定画面「PCサーバー接続」で、Windows サーバーのアドレス（LAN または Tailscale 等）と認証情報を設定します。

## 注意事項

- iOS 版 `.ipa` は未署名のため、そのままではインストールできません。
- サーバー側バイナリはコード署名されていないため、Windows SmartScreen の警告が表示される場合があります。
- 各種サービスの利用規約および著作権法を遵守し、個人の責任において利用してください。
