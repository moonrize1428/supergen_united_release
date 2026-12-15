<p align="center">
  <img src="assets/sgu-logo.jpg" alt="SGU – SuperGen UNITED" width="720">
</p>

<p align="center">
  <a href="README.ko.md">한국어</a> · <a href="README.en.md">English</a> · <b>日本語</b>
</p>

<p align="center">
  <a href="https://github.com/moonrize1428/supergen_united_release/releases/latest"><img src="https://img.shields.io/github/v/release/moonrize1428/supergen_united_release?include_prereleases&label=%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89" alt="ダウンロード"></a>
  <img src="https://img.shields.io/badge/Android-APK-3DDC84?logo=android&logoColor=white" alt="Android">
  <img src="https://img.shields.io/badge/PC-Windows%20%7C%20macOS%20%7C%20Linux-6E40C9" alt="PC">
  <img src="https://img.shields.io/badge/license-PolyForm%20Noncommercial%201.0.0-orange" alt="License">
</p>

---

## 概要: SuperGen UNITED

**SGU(SuperGen UNITED)** は、[RisuAI](https://github.com/kwaroran/RisuAI) 用の **キャラクターカード・モジュール・プラグイン・ペルソナ** の制作を手助けする AI ツールです。
難しい予備知識がなくても、作りたい内容や編集の依頼を入力するだけで、LLM がフィールドを直接読み、新しく書いたり手直ししたりします。新しい素材を一から作ることも、既存の素材を好みどおりに直すこともできます。

## 主な機能

### 1) LLM で作るキャラクターカードと素材
- **キャラクターカード・ペルソナ・モジュール・プラグイン** を 1 つのプロジェクトでまとめて扱える
- 作業室で依頼すると、AI が必要なフィールドだけを開いて直接作成・修正
- **NovelAI と連携** して、キャラクターアイコンや追加のアセット画像まで制作可能
- 完成した結果は追加の編集なしで、そのまま RisuAI で使用可能

### 2) 初心者にはやさしく、慣れたユーザーにはさらに便利に
- RisuAI の予備知識が少なくても、簡単な依頼だけでキャラクターを作れます
- 熟練者にとっては、さらに便利なツールとして使えます
  - 他のプロジェクトをリファレンスとして参照させられる
  - カードの検収・スクリプトの文法チェック機能
  - 元に戻す/やり直し、バージョン履歴に対応
  - トークン使用状況と予想請求額を確認可能
  - テキスト編集ツールにより、大規模なテキスト編集でもトークンを大幅に節約
  - キャッシュ最適化でコストを削減
  - インペイント・Enhance・アップスケール・Precise Reference など、画像生成のための細かな機能に対応
  - PC ↔ モバイル連携でデータを共有でき、PC 向けの機能をモバイルからも使える
  - LLM にブラウザを持たせ、詳しい資料調査を任せられる
  - LLM が自分で作業を分割して進められる

### 3) すぐに使えるプリセット・テンプレート・資料
- キャラクター・ペルソナの説明文から画像生成用のテンプレートまで用意されています
- RisuAI の CBS・スクリプト文法と関連資料を内蔵
- テンプレートを探し回ったり自作したりしなくても、基本的なテンプレートが一通りそろっています

### 4) さまざまなプロバイダー、1 つつなぐだけですぐ開始
- 多くの AI プロバイダー・モデルと連携できます
- 面倒な準備は不要で、**プロバイダーを 1 つ接続するだけ** ですぐに作業を始められます

## ダウンロード

[**Releases**](https://github.com/moonrize1428/supergen_united_release/releases) から入手できます。

| プラットフォーム | ファイル | 説明 |
|---|---|---|
| Android | `SGU-<バージョン>-android.apk` | ダウンロードしてインストール |
| Windows | `SGU-<バージョン>-win-x64-setup.exe` | インストーラー版(通常はこちら) |
| Windows | `SGU-<バージョン>-win-x64.7z` | ポータブル版(インストール不要)。展開して実行。ウイルス対策ソフトがインストーラーをブロックする場合はこちら |
| macOS | `SGU-<バージョン>-mac-arm64.zip` / `-mac-x64.zip` | Apple Silicon(M1 以降)/ Intel。署名されていないアプリのため、初回起動時に許可が必要です |
| Linux | `SGU-<バージョン>-linux-x64.AppImage` / `.tar.xz` | AppImage は実行権限を付けてそのまま実行、tar.xz は展開して実行 |

> AI 機能を使うには利用するプロバイダーの API キーが、画像生成には NovelAI のサブスクリプションが必要です。

## ライセンス

[PolyForm Noncommercial License 1.0.0](LICENSE)

個人・学習・趣味・非営利の目的であれば、自由に使用・改変・再配布できます。**商用利用は許可されていません。**

SGU で作った成果物(キャラクターカード・ペルソナ・モジュール・プラグイン・生成した画像など)は、このライセンスの制約を受けません。
