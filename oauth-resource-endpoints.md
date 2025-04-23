# Resource Endpoints

OAuth の Resource Owner としてのエンドポイント一覧

OAuth で認証して Access Token を得たら、ここの API を使えるようになるよ～みたいな感じでとらえてもらえれば

## 共通仕様

- URL の prefix として `https://id.maximum.vc/oauth/resources` をつけてください
  - 例えば、 `GET /authuser` なら `https://id.maximum.vc/oauth/resources/authuser` に GET を投げてください
- Header に含めてください:
  ```plaintext
  Authorization: Bearer [取得した Access Token]
  ```

## GET `/authuser`

Access Token に紐づくユーザーの基本情報を取得します。

Scopes Needed:
- `read:basic_info`

Returns:
```ts
interface UserInfo {
	id: string;
	display_id: string | undefined;
	display_name: string | undefined;
	profile_image_url: string | undefined;
	roles: string[];
}
```