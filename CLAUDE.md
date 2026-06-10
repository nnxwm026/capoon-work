# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## プロジェクト概要

ビルドツール・依存ライブラリなしの純粋なバニラJS製ポモドーロタイマー。単一の静的HTMLファイル（`pomodoro-timer/index.html`）がすべてのHTML・CSS・JavaScriptを内包している。

## 開発・実行方法

ビルド不要。ブラウザで直接開くだけで動作する：

```
open pomodoro-timer/index.html
# または任意のHTTPサーバーで配信
python3 -m http.server 8080 --directory pomodoro-timer
```

テスト・リント・トランスパイルの設定はなし。変更後はブラウザでの動作確認が唯一の検証手段。

## アーキテクチャ

### ステートマシン

アプリ全体の状態は以下のモジュールレベル変数で管理：

| 変数 | 型 | 役割 |
|---|---|---|
| `currentMode` | `'work' \| 'short' \| 'long'` | 現在のモード |
| `remaining` / `totalSecs` | number | 残り秒数／合計秒数（進捗リング計算に使用） |
| `completedWork` | number | 直近の長い休憩以降に完了した作業セッション数 |
| `running` | boolean | タイマー動作中かどうか |

### セッションサイクル

`work × 4 → long` の自動遷移が `onSessionComplete()` に実装されている。4回の作業セッション完了後は `completedWork` をリセットして長い休憩へ移行。スキップ（`skip()`）も同じ `onSessionComplete()` を経由する。

### SVG進捗リング

半径115のSVG円の `stroke-dashoffset` を `CIRCUMFERENCE * (1 - progress)` で更新することで円形プログレスを表現。`CIRCUMFERENCE = 2π × 115 ≈ 722.6`。

### テーマシステム

`body[data-mode="work|short|long"]` に対して CSS カスタムプロパティ `--accent` を切り替え。アクセントカラーはリング・タブ・トースト・zzz文字など全UIで共有。

### 音声通知

セッション完了時に Web Audio API でビープ音を3連続生成（`beep()`）。AudioContextは呼び出しのたびに新規生成するため、ユーザーインタラクションなしでの自動再生制限を受けにくい構造。

### 猫アニメーション

5分ごとに `setInterval` で `.cat-active` クラスを付与→3秒後に除去するだけのシンプルな実装。zzz文字は通常時に CSS アニメーションで常時浮き上がる。
