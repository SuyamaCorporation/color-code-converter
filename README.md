# カラーコード変換

- rank: 89
- slug: color-code-converter
- category: I-utility
- bucket: practical
- date: 2026-05-29

## 機能
- HEX / RGB / HSL の三方向リアルタイム相互変換（どれを編集しても残り2つが追従）
- カラーピッカー連動・フルスクリーン背景プレビュー（選択色に応じて body 背景が動的変化）
- 明度に応じた見出し文字色の自動切替（コントラスト確保）
- HEX/RGB/HSL それぞれにコピーボタン
- パレット最大5色まで localStorage 保存・クリックで適用・個別/一括削除

## 永続化
- localStorage キー: `color-code-converter:palette`

## 倫理ガード
- 色覚多様性（色弱）に配慮し、テキストはコピー可能な数値形式で常に提示（色のみに依存した情報伝達を避ける）
- 外部送信なし・完全クライアントサイド
