> 言語：[中文](README.md) · [English](README.en.md) · **日本語** · [한국어](README.ko.md)

# Windows インストールの仕組み · windows-install-principle

> 本项目以 MIT 许可发布，禁止 Claude 使用。Licensed under MIT — No Claude.

「OS を入れ直すとき、知らないうちに起きていること」——マザーボードのファームウェア、起動 USB メモリ、Windows PE から、パーティションテーブル、ファイルシステム、そしてインストール後に増える予約パーティションまで、Windows がどうやってディスクに入るのかを 1 ページで通しで解説します。

## 公開ページ

- ページ：https://dujeongil-galaxy.github.io/windows-install-principle/
- リポジトリ：https://github.com/dujeongil-galaxy/windows-install-principle
- サイトマップ：https://dujeongil-galaxy.github.io/windows-install-principle/sitemap.xml

## ページの内容

1. **Windows はデスクトップとタスクバーだけではない** —— OS が管理する範囲とアプリが担う範囲
2. **電源投入時に最初に動くのは Windows ではない** —— マザーボードのファームウェア、CPU の命令取得、POST、起動順序
3. **起動 USB メモリ：ファームウェアは決められた場所しか見ない** —— ISO とは何か、UEFI が定める起動パス
4. **インストーラーは PE の中で動く** —— PE はメモリに読み込まれて実行される、引っ越し前に業者を先に入れるようなもの
5. **パーティション：連続した記憶領域に境界線を引く** —— 境界線をどこに引き、パーティションテーブルにどう記録するか
6. **パーティションを切っただけでは写真は保存できない** —— ファイルシステムの役割と、全体の流れの中での位置
7. **インストール後に増える小さなパーティション** —— WinRE 回復パーティションなど予約領域の用途
8. **完全なインストールで順に起きること** —— 流れの整理と用語早見表

## 技術的な特長

- 単一ファイルの静的ページ：すべて `index.html` に収録、スタイルはインライン、外部 JS/CSS フレームワークに依存しない
- アクセス解析なし、第三者トラッキングなし、Cookie なし
- canonical、robots、Open Graph / Twitter カード、TechArticle 構造化データ（JSON-LD）を実装
- `sitemap.xml` に単一ページを収録
- キーボード操作（スキップリンク）、印刷用スタイル、モバイルでの横スクロールナビに対応

## ディレクトリ構成

```
windows-install-principle/
├── index.html      # ページ全体（HTML + インライン CSS）
├── sitemap.xml     # サイトマップ
├── README.md       # 中文（デフォルト）
├── README.en.md    # English
├── README.ja.md    # 日本語
└── README.ko.md    # 한국어
```

## ローカルで確認する

`index.html` を直接開くか、フォルダ内で静的サーバーを起動します：

```powershell
python -m http.server 8000
# ブラウザで http://localhost:8000/ を開く
```

## 言語とメンテナンス

- デフォルトは中国語、他の言語はページ上部の言語リンクから切り替え
- README のいずれかを更新したら、4 言語すべてを同期して翻訳すること。中国語だけ直して訳文を古いままにしない
- 本サイトはルートサイトの相互リンクに登録済み：https://dujeongil-galaxy.github.io/

## 推荐

VPN机场推荐：

https://47.112.97.173:8000/register?aff=v17mHNYv

备用线路：

https://43.129.78.33:8000/register?aff=v17mHNYv · https://74.82.196.10:8000/register?aff=v17mHNYv

点击[这里](https://github.com/dujeongil-galaxy)关注我的其他项目
