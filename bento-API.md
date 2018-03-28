# マスター取得

## リクエスト
`GET /api/masters/all`

### パラメータ
なし

## レスポンス
JSON形式：キーはGoogle Cloud Datastore の種類、値はその種類のエンティティすべて

| key | 型 | 説明 |
|:-----------|:-----------:|:------------|
| okazu | 配列 |  |
|　label | 文字列 | おかずの名称 | 
|　value | 文字列 | おかずの値 |
|　price | 整数 | おかずの値段 |
|　dayofweek | 整数 | 曜日が決まっていれば曜日の値（月:1～）、決まってなければnull | 
| gohan | 配列 |  |
|　label | 文字列 | ごはんの名称 | 
|　value | 文字列 | ごはんの値 |
|　price | 整数 | ごはんの値段 |


# 注文取得（個人）

## リクエスト
`GET /api/orders/{week}`

### パラメータ
`week`: 対象週の月曜日の日付（yyyy-MM-dd）

## レスポンス

# 注文（個人）

## リクエスト
`POST /api/orders/{week}`

### パラメータ
`week`: 対象週の月曜日の日付（yyyy-MM-dd）
### ボディ

## レスポンス

# 注文状況取得

## リクエスト
`GET /api/orders/all/{week}`

### パラメータ
`week`: 対象週の月曜日の日付（yyyy-MM-dd）

## レスポンス
