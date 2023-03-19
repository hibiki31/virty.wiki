# API

## 初回セットアップ機能

`/api/auth/version`にアクセスし、`initialized`が`false`の場合、`/api/auth/setup`で管理ユーザを作成

```json
{
  "initialized": false,
  "version": "3.0.2"
}
```