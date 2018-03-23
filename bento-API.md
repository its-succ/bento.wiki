# マスター取得

## リクエスト
`GET /api/masters/all`

## レスポンス

# 注文取得（個人）

## リクエスト
`GET /api/orders/{week}`

### パラメータ
`week`: 対象週の月曜日の日付（yy-mm-dd）

## レスポンス

# 注文（個人）

## リクエスト
`POST /api/orders/{week}`

### パラメータ
`week`: 対象週の月曜日の日付（yy-mm-dd）
### ボディ

## レスポンス

# 注文状況取得

## リクエスト
`GET /api/orders/all/{week}`

### パラメータ
`week`: 対象週の月曜日の日付（yy-mm-dd）

## レスポンス
