# API

## 方針

- DeleteでJson送るの禁止、URL/idとparamsでやる
- モデル定義
- 

## 初回セットアップ機能

`/api/version`にアクセスし、`initialized`が`false`の場合、`/api/auth/setup`で管理ユーザを作成

```json
{
  "initialized": false,
  "version": "3.0.2"
}
```