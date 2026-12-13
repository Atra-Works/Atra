<h1 align="center">
  <img src="docs/assets/icon.png" width="64" valign="middle" alt="Atra icon">&nbsp;Atra
</h1>

<p align="center">
  <img src="https://img.shields.io/badge/status-PoC-orange" alt="Status: PoC">
  <img src="https://img.shields.io/badge/version-0.1.0-blue" alt="Version 0.1.0">
  <img src="https://img.shields.io/badge/platform-macOS%20%7C%20Windows-lightgrey" alt="Platform: macOS | Windows">
</p>

<h2 align="center">散らばった仕事のシグナルを、ひとつの「Work」に。</h2>

<p align="center">
  Slack・Gmail・Google カレンダー・GitHub などに散らばった連絡や変更を集め、<br>
  関係するシグナルを「Work」単位にまとめます。どう扱うかの最終判断は、いつもあなたが行います。
</p>

<h3 align="center">Atra をダウンロード</h3>

<table align="center">
  <tr>
    <td align="center" width="220">
      <a href="https://github.com/Atra-Works/atra-release/releases/latest/download/Atra-0.1.0-arm64-unsigned.dmg"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/os/apple-white.svg"><img src="docs/assets/os/apple-black.svg" width="56" alt="macOS"></picture></a><br>
      <b>macOS</b><br>
      <a href="https://github.com/Atra-Works/atra-release/releases/latest/download/Atra-0.1.0-arm64-unsigned.dmg">Apple Silicon（.dmg）</a><br>
      <a href="https://github.com/Atra-Works/atra-release/releases/latest/download/Atra-0.1.0-x64-unsigned.dmg">Intel（.dmg）</a>
    </td>
    <td align="center" width="220">
      <a href="https://github.com/Atra-Works/atra-release/releases/latest/download/Atra-0.1.0-x64-unsigned.exe"><img src="docs/assets/os/windows.svg" width="56" alt="Windows"></a><br>
      <b>Windows</b><br>
      <a href="https://github.com/Atra-Works/atra-release/releases/latest/download/Atra-0.1.0-x64-unsigned.exe">x64（.exe）</a><br>
      &nbsp;
    </td>
  </tr>
</table>

<p align="center">
  <img src="docs/assets/readme-projects.png" width="960" alt="Atra の Projects 画面：左で Claude Code CLI、右で Mermaid の図入り Markdown ノート">
</p>

## 機能

### Projects — Claude Code とセッションノート

プロジェクトごとに Claude Code / Codex を CLI のまま起動して管理できます。右側のセッションノートは Markdown エディタで、Mermaid の図や画像を貼りながら方針や TODO を残せます（デスクトップ版・macOS）。上の画面がその例です。

### Board ビュー

進行中の仕事を「対応が必要」「レビュー中」「進行中」「ブロック中」で一覧できます。各カードには、根拠になったシグナル（Slack・Gmail・カレンダーなど）が付いています。

<p align="center">
  <img src="docs/assets/readme-hero.png" width="100%" alt="Work ボード">
</p>

### List ビュー

同じ Work を、ステータスごとの一覧で素早く見渡せます。カードを開かなくても、シグナルの出どころと最終更新が一行で分かります。

<p align="center">
  <img src="docs/assets/readme-list.png" width="100%" alt="List ビュー">
</p>

### Calendar ビュー

Work ごとに、シグナルが届いた期間をカレンダー上の帯で表示します。日・平日・週・月で切り替えられます。

<p align="center">
  <img src="docs/assets/readme-calendar.png" width="100%" alt="Calendar ビュー（平日）">
</p>

### Inbox で判断する

新しいシグナルごとに、既存の Work の更新か、新しい Work か、矛盾かを Atra が提案します。採用するかどうかはあなたが決めます。

<p align="center">
  <img src="docs/assets/readme-inbox.png" width="100%" alt="Inbox 画面">
</p>

**ほかにも:**

- **Nango 経由の接続:** Slack・GitHub・Google への接続は Nango で管理します。アプリにパスワードを保存しません。
- **ローカルで処理:** 取得したデータはお使いの端末上で処理します。

---

## インストール

### デスクトップ — macOS・Windows

- macOS（Apple Silicon）: [Atra-0.1.0-arm64-unsigned.dmg](https://github.com/Atra-Works/atra-release/releases/latest/download/Atra-0.1.0-arm64-unsigned.dmg)
- macOS（Intel）: [Atra-0.1.0-x64-unsigned.dmg](https://github.com/Atra-Works/atra-release/releases/latest/download/Atra-0.1.0-x64-unsigned.dmg)
- Windows（x64）: [Atra-0.1.0-x64-unsigned.exe](https://github.com/Atra-Works/atra-release/releases/latest/download/Atra-0.1.0-x64-unsigned.exe)
- [すべてのリリース](https://github.com/Atra-Works/atra-release/releases)

> [!IMPORTANT]
> この PoC 版は**署名していません**。初回起動時に OS の警告が表示されます。
> - **macOS:** アプリを右クリック →「開く」を選び、表示されたダイアログでもう一度「開く」を押します。
> - **Windows:** SmartScreen の警告で「詳細情報」→「実行」を押します。

> [!NOTE]
> Windows 版は「インストールと起動ができること」を目標にした段階です。Projects（ターミナル連携）など一部の機能は使えません。

---

## テスターの方へ

- この PoC は招待されたテスター向けです。ログインには、登録済みのアカウントが必要です。
- 外部のテスターの方は、**業務上の実データを接続しないで**お試しください。
- 不具合や気づいたことは、担当者までお知らせください。

---

## ライセンス

© Atra Works. All rights reserved.
