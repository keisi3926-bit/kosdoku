# KEISHI'S ENTRANCE 共通基盤

全ゲーム共通の開始画面（ブランドスプラッシュ）基盤。作者のブランドロゴと開始ジングルで全タイトルを開く。

## 資産（バイナリは正本リポジトリ側に格納）

| ファイル | 内容 | サイズ |
|---|---|---|
| `assets/brand/keishis-entrance-logo.png` | 「KEISHI'S ENTRANCE」ロゴ（黒背景・銀文字） | 1,347,197 bytes |
| `assets/brand/sweet-wind-jingle.mp3` | 開始ジングル（14.48秒） | 342,732 bytes |

- 正本の置き場所： `king-of-slipper` リポジトリおよび `pollen-destroy-survivor` リポジトリの `assets/brand/`（両者同一ファイル）
- このリポジトリ（kosdoku）の `kuttsuke/index.html` には単一ファイルビルドとして base64 埋め込み済み

## 構成ファイル（このフォルダ）

- `brand-splash.js` — スプラッシュ制御クラス `KeishisEntranceSplash`（本家と同一コード）
- `brand-splash.css` — `.brand-splash` 関連スタイル抜粋

## 使い方

1. HTML にスプラッシュ要素を置く：
   ```html
   <body class="brand-splash-active">
     <div id="brandSplash" class="brand-splash" aria-hidden="true">
       <img id="brandSplashLogo" class="brand-splash__logo" alt="">
     </div>
     <main class="game-shell"> ...ゲーム本体... </main>
   ```
2. `brand-splash.css` を読み込む（スプラッシュ表示中は `.game-shell` が隠れる）。
3. ゲーム本体より前に `brand-splash.js` を読み込む。読み込みと同時にスプラッシュが開始する（ロゴ表示 4.5 秒＋ジングル、タップでスキップ可）。
4. 終了時に `window` へ `keishis-splash-finished` イベントが発火する。ゲーム側はこれを受けてタイトル画面を出す。
5. タイトル復帰時は `window.replayKeishisEntranceSplash()` で再演できる。

## 仕様メモ

- ジングルはフェードイン／アウト付き、最大音量 0.65（設定 `bgmVolume` と連動）。
- 音声設定は localStorage キー `pollenDestroySlipperAudioSettings` を参照する（共通コードの仕様。そのまま使う）。
- iOS 等ではユーザー操作前の音声自動再生がブロックされることがある。その場合スプラッシュは無音で進み、エラーにはならない（共通コードの既定動作）。
- ゲーム側 BGM との二重再生を避けること（くっつけ！KOS ではタイトル画面ジングル→開始で専用曲『ころころKOS♪』へ切り替える実装）。

## 適用済みタイトル

- King of Slipper（king-of-slipper）
- 花粉滅殺サバイバー（pollen-destroy-survivor）
- くっつけ！KOS（このリポジトリ、2026-12-06 適用）
