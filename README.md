# ScrollStitch Releases

ScrollStitch のリリースバイナリを配布するためのリポジトリです。

## ScrollStitch とは

ScrollStitch は、Web ページや地図など、スクロールが必要な広範囲なコンテンツをキャプチャし、一枚の大きな画像として保存するための Windows デスクトップアプリケーションです。

### 主な機能

- マウスドラッグによる直感的なキャプチャ領域指定
- 指定領域の自動スクロールとタイルキャプチャ
- キャプチャしたタイル画像の自動結合
- 詳細なキャプチャパラメータ設定 (スクロール時間、待機時間、グリッド分割数)
- 設定の自動保存・読み込み、および JSON ファイルでのエクスポート/インポート
- ESC キーによるキャプチャ処理の安全な中断
- Velopack によるアプリ内自動アップデート

## ダウンロード

[Releases ページ](https://github.com/staticWagomU/ScrollStitch-releases/releases) から最新バージョンをダウンロードできます。

| ファイル | 説明 |
|---------|------|
| `ScrollStitch-win-Setup.exe` | インストーラー (推奨) |
| `ScrollStitch-win-Portable.zip` | ポータブル版 |

インストーラーでインストールした場合、以降のアップデートはアプリ起動時に自動で検知・適用されます。

## 動作環境

- Windows 10 / 11
- .NET 9.0 Runtime (同梱済み)

## 自動アップデートについて

このリポジトリは [Velopack](https://velopack.io/) による自動アップデートの配信元として使用されています。ScrollStitch はアプリ起動時にこのリポジトリの GitHub Releases を確認し、新しいバージョンがある場合はデルタアップデートを自動的にダウンロード・適用します。

## リンク

- [ScrollStitch 公式サイト](https://scrollstitch.tataeru.com/)
- [マニュアル](https://scrollstitch.tataeru.com/manual)

## ライセンス

MIT License
