# テトリスゲーム — 要件分解書

## 目的

ブラウザ上で動作するテトリスゲームを新規開発する。
シングルプレイヤー向けの標準的なテトリスを、モダンなWeb技術スタックで実装する。

## 背景

- リポジトリは初期状態（READMEのみ）であり、ゼロからの構築が必要
- 日本語のREADMEが存在するため、UIは日本語対応を想定する（**推測**）
- ターゲットはデスクトップブラウザ（**推測**: モバイル対応は初期スコープ外）

## 制約

- **技術スタック（推測）**: TypeScript + HTML5 Canvas + Vite
  - 理由: 型安全性・ビルド速度・ゲーム描画の相性を考慮
- **外部ライブラリ最小化**: ゲームロジックにフレームワーク（React等）は使用しない（**推測**）
- **ブラウザ互換性**: モダンブラウザ（Chrome, Firefox, Safari, Edge 最新版）
- **ライセンス**: 未指定（**推測**: MITを仮定）

## 完了条件

1. `npm run dev` でローカル開発サーバーが起動し、ブラウザでテトリスがプレイできる
2. 7種のテトリミノ（I, O, T, S, Z, J, L）が正しく出現・回転・落下する
3. ライン消去・スコア計算・レベルアップ（落下速度増加）が機能する
4. ゲームオーバー判定と再スタートが可能
5. `npm test` で主要ロジックのユニットテストが通過する
6. `npm run build` で本番ビルドが成功する

## 影響範囲

新規プロジェクトのためコード上の影響はなし。以下が新規に追加される：

| カテゴリ | 追加対象 |
|---------|---------|
| 設定 | `package.json`, `tsconfig.json`, `vite.config.ts`, `.gitignore` |
| ソース | `src/` 配下の全ファイル |
| テスト | `tests/` 配下の全ファイル |
| 静的ファイル | `index.html`, `public/` |
| ドキュメント | `docs/`, `README.md`（更新） |

## テスト観点

| # | 観点 | 対象 | 種別 |
|---|------|------|------|
| T1 | テトリミノの形状定義が7種すべて正しいこと | モデル層 | Unit |
| T2 | 回転（SRS: Super Rotation System）が正しく動作すること | モデル層 | Unit |
| T3 | 壁蹴り（Wall Kick）が正しく動作すること | モデル層 | Unit |
| T4 | 衝突判定（壁・床・他ブロック）が正しいこと | モデル層 | Unit |
| T5 | ライン消去判定（1〜4ライン同時消去） | モデル層 | Unit |
| T6 | スコア計算（消去ライン数×レベル係数） | モデル層 | Unit |
| T7 | ゲームオーバー判定（ブロックが積み上がった時） | モデル層 | Unit |
| T8 | レベルアップと落下速度の変化 | モデル層 | Unit |
| T9 | キーボード入力で操作可能なこと | 手動 | E2E |
| T10 | 画面描画が60fpsで安定すること | 手動 | Performance |

## 実装順序

以下の各タスクは、そのまま実装指示として使用できる粒度で記述する。

---

### Task 1: プロジェクト初期セットアップ

**ゴール**: 開発環境を構築し、空のアプリケーションがブラウザで表示される状態にする

**作業内容**:
1. `npm init` でプロジェクトを初期化
2. 依存関係をインストール:
   - `typescript` (devDependency)
   - `vite` (devDependency)
   - `vitest` (devDependency)
3. `tsconfig.json` を作成（`strict: true`, `target: "ES2020"`, `module: "ESNext"`）
4. `vite.config.ts` を作成
5. `.gitignore` を作成（`node_modules/`, `dist/`）
6. `index.html` を作成（Canvas要素を含む）
7. `src/main.ts` を作成（Canvasに「Hello Tetris」と描画する最小コード）
8. `package.json` に scripts を追加: `dev`, `build`, `test`

**完了条件**: `npm run dev` でブラウザに「Hello Tetris」が表示される

---

### Task 2: 定数・型定義

**ゴール**: ゲーム全体で使用する定数と型を定義する

**作業内容**:
1. `src/constants.ts` を作成:
   - ボードサイズ: `BOARD_WIDTH = 10`, `BOARD_HEIGHT = 20`
   - セルサイズ: `CELL_SIZE = 30`（ピクセル）
   - 初期落下速度: `INITIAL_DROP_INTERVAL = 1000`（ミリ秒）
   - レベルアップ閾値: `LINES_PER_LEVEL = 10`
   - スコアテーブル: `[0, 100, 300, 500, 800]`（0〜4ライン消去）
2. `src/types.ts` を作成:
   - `Position = { x: number; y: number }`
   - `TetrominoType = 'I' | 'O' | 'T' | 'S' | 'Z' | 'J' | 'L'`
   - `CellState = TetrominoType | null`
   - `Board = CellState[][]`（20行×10列）
   - `GameState = 'playing' | 'paused' | 'gameover'`
   - `Tetromino = { type: TetrominoType; position: Position; rotation: number; shape: number[][] }`

**完了条件**: 型エラーなくコンパイルが通る

---

### Task 3: テトリミノ定義と回転ロジック

**ゴール**: 7種のテトリミノの形状と回転を実装し、テストで検証する

**作業内容**:
1. `src/tetrominos.ts` を作成:
   - 各テトリミノの4回転分の形状を2次元配列で定義
   - 各テトリミノの色を定義
   - SRS（Super Rotation System）のWall Kickテーブルを定義
   - `getShape(type, rotation): number[][]` — 指定回転の形状を返す
   - `getWallKicks(type, fromRotation, toRotation): Position[]` — Wall Kickオフセットを返す
2. `tests/tetrominos.test.ts` を作成:
   - 全7種×4回転の形状が正しいことを検証
   - Wall Kickテーブルの存在確認

**完了条件**: `npm test` でテトリミノ関連テストがすべてパスする

---

### Task 4: ボード管理と衝突判定

**ゴール**: ゲームボードの状態管理と衝突判定を実装する

**作業内容**:
1. `src/board.ts` を作成:
   - `createBoard(): Board` — 空のボードを生成
   - `isValidPosition(board, tetromino): boolean` — テトリミノが有効な位置にあるか判定
   - `placeTetromino(board, tetromino): Board` — テトリミノをボードに固定
   - `clearLines(board): { board: Board; linesCleared: number }` — 揃ったラインを消去
   - `isGameOver(board, tetromino): boolean` — ゲームオーバー判定
2. `tests/board.test.ts` を作成:
   - 空ボード生成の検証
   - 壁衝突の検証（左端・右端・下端）
   - 他ブロックとの衝突検証
   - 1行・2行・3行・4行消去の検証
   - ゲームオーバー判定の検証

**完了条件**: `npm test` でボード関連テストがすべてパスする

---

### Task 5: ゲームロジック（コアエンジン）

**ゴール**: テトリミノの移動・回転・落下・固定を含むゲームのコアループを実装する

**作業内容**:
1. `src/game.ts` を作成:
   - `Game` クラス（またはオブジェクト）:
     - 状態: `board`, `currentTetromino`, `nextTetromino`, `score`, `level`, `linesCleared`, `gameState`
     - `start()` — ゲーム開始（ボード初期化、最初のテトリミノ生成）
     - `moveLeft()` / `moveRight()` / `moveDown()` — 移動（衝突時は無視）
     - `rotate()` — 回転（Wall Kick適用）
     - `hardDrop()` — 即座に最下部まで落下
     - `tick()` — 時間経過による自動落下（1段下げ、着地時は固定→ライン消去→次のテトリミノ）
     - `getDropInterval(): number` — 現在レベルに応じた落下間隔を返す
     - `reset()` — ゲームリセット
   - テトリミノ生成はランダム（7-bag方式: **推測**）
2. `tests/game.test.ts` を作成:
   - 移動・回転の正常系/異常系テスト
   - ハードドロップのテスト
   - ライン消去→スコア加算のテスト
   - レベルアップのテスト
   - ゲームオーバー時の状態遷移テスト

**完了条件**: `npm test` でゲームロジック関連テストがすべてパスする

---

### Task 6: レンダリング（Canvas描画）

**ゴール**: ゲーム状態をCanvasに描画する

**作業内容**:
1. `src/renderer.ts` を作成:
   - `Renderer` クラス:
     - `constructor(canvas: HTMLCanvasElement)` — Canvas/Contextの初期化
     - `render(game: Game)` — 1フレーム分の描画:
       - ボードのグリッド線
       - 固定済みブロック（テトリミノ種別ごとに色分け）
       - 現在操作中のテトリミノ
       - ゴースト表示（テトリミノの落下予測位置を半透明で表示）
       - Next表示（次のテトリミノ）
       - スコア・レベル・消去ライン数
       - ゲームオーバー画面
2. `src/colors.ts` を作成:
   - テトリミノ種別→色のマッピング
   - I: シアン, O: 黄, T: 紫, S: 緑, Z: 赤, J: 青, L: オレンジ

**完了条件**: ゲーム状態を渡すとCanvasに正しく描画される（手動確認）

---

### Task 7: 入力ハンドリングとゲームループ統合

**ゴール**: キーボード操作を受け付け、ゲームループでリアルタイムに動作するようにする

**作業内容**:
1. `src/input.ts` を作成:
   - `InputHandler` クラス:
     - キーマッピング:
       - `←` / `→`: 左右移動
       - `↓`: ソフトドロップ
       - `↑`: 回転
       - `Space`: ハードドロップ
       - `P`: ポーズ
       - `R`: リスタート（ゲームオーバー時）
     - キーリピート制御（DAS: Delayed Auto Shift）（**推測**: 初期は簡易実装）
     - `destroy()` — イベントリスナーの解除
2. `src/main.ts` を更新:
   - `requestAnimationFrame` によるゲームループ
   - `Game` + `Renderer` + `InputHandler` の統合
   - 落下タイマーの管理（`getDropInterval()` に基づく）

**完了条件**: ブラウザでテトリスがプレイ可能な状態になる

---

### Task 8: UIスタイリングと仕上げ

**ゴール**: 見た目を整え、プレイ体験を向上させる

**作業内容**:
1. `src/style.css`（または `index.html` 内 `<style>`）:
   - 背景色を暗色に設定
   - Canvasを画面中央に配置
   - フォント設定（スコア表示用）
2. ゲーム開始画面の追加:
   - 「Press Enter to Start」の表示
   - タイトル表示
3. ポーズ画面:
   - 「PAUSED」のオーバーレイ表示
4. ゲームオーバー画面:
   - 最終スコア表示
   - 「Press R to Restart」の表示
5. `README.md` を更新:
   - 操作方法
   - セットアップ手順（`npm install` → `npm run dev`）
   - スクリーンショット用のプレースホルダー

**完了条件**: 見た目が整い、画面遷移が自然に行われる

---

## 推測箇所の一覧

| # | 推測内容 | 根拠 | 代替案 |
|---|---------|------|--------|
| 1 | 技術スタック: TypeScript + Vite + Canvas | ゲーム描画に最適、シンプル構成 | React + CSS Grid, Phaser.js |
| 2 | UIは日本語対応 | READMEが日本語 | 英語のみ |
| 3 | モバイル対応はスコープ外 | 初期実装のため | タッチ操作も含める |
| 4 | ゲームフレームワーク不使用 | 学習目的のプロジェクトと推定 | Phaser.js使用 |
| 5 | 7-bag方式のテトリミノ生成 | 公式テトリスガイドラインに準拠 | 完全ランダム |
| 6 | SRS（Super Rotation System）準拠 | 現代テトリスの標準 | 簡易回転 |
| 7 | DAS（Delayed Auto Shift）は簡易実装 | 初期実装のため | 本格的DAS/ARR実装 |
| 8 | MIT License | OSS標準 | 未指定のまま |

---

## Codex向け実行指示

各タスクは上記の **Task 1 → Task 8** の順に実行してください。
各タスク完了後に `npm test`（Task 2以降）と `npm run dev`（Task 1以降）で動作確認を行ってください。

タスク間の依存関係:
```
Task 1 (セットアップ)
  └→ Task 2 (定数・型)
       └→ Task 3 (テトリミノ) ─┐
       └→ Task 4 (ボード) ────┤  ← Task 3, 4 は並行実装可能
                               ├→ Task 5 (ゲームロジック)
                               │    └→ Task 6 (レンダリング) ─┐
                               │                              ├→ Task 7 (入力・統合)
                               │                              │    └→ Task 8 (UI仕上げ)
```
