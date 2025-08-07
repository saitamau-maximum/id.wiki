# OAuth で出るエラーについて

## Authorization Endpoint

> [!NOTE]
> Bad Request 系のエラーは OAuth Client 側にリダイレクトされません。
> OAuth Resource Owner (OAuth で「同意する」「拒否する」を選ぶユーザー) 側でこのエラーが表示されます。
>
> それ以外のエラーは、クエリパラメータで指定 または IdP システムに登録 された redirect_uri に対して、クエリパラメータに `error`, `error_description`, `error_uri`, `state` が付与されてリダイレクトされます。

### Bad Request: invalid client_id

`client_id` がクエリパラメータに存在しないか、複数存在しているようです。
クエリパラメータを確認してください。

### Bad Request: client_id not registered

`client_id` が IdP システムで登録されていません。
<https://id.maximum.vc/oauth-apps> に登録されているか確認してください。

### Bad Request: invalid redirect_uri

`redirect_uri` がクエリパラメータに複数存在しているようです。
クエリパラメータを確認してください。

### Bad Request: redirect_uri not registered

`redirect_uri` がクエリパラメータで渡されていないうえ、 IdP システム上でも登録されていません。
クエリパラメータに `redirect_uri` を付与するか、 IdP システム上で登録してください。

### Bad Request: ambiguous redirect_uri

`redirect_uri` がクエリパラメータで渡されていませんが、 IdP システム上では複数登録されています。
クエリパラメータに `redirect_uri` を付与してください。

### Bad Request: invalid redirect_uri

クエリパラメータで指定された `redirect_uri` は絶対 URI (`https://example.com/foo/bar` の形) ではないようです。
相対 URL (`./foo/bar` の形) になっていないか確認してください。

### Bad Request: redirect_uri not registered

クエリパラメータで指定された `redirect_uri` は、 IdP システム上で登録されているどの URI とも異なっています。
セキュリティ上のリスクがあるため、続行させるわけにはいきません。
IdP システム上での URI に登録されているか確認してください。
なお、 `redirect_uri` 内のクエリパラメータ (`?foo=bar`) は登録されているものと異なっていても問題ありません。

### Bad Request: too many state

クエリパラメータで指定されている `state` が複数存在しているようです。
クエリパラメータを確認してください。

### invalid_request: response_type required

クエリパラメータで `response_type` が指定されていません。

### unsupported_response_type: only 'code' is supported

IdP では `response_type=code` (Authorization Code Flow) のみがサポートされています。
それ以外を使用したい場合、その理由を書いて Issue に投げてください。

### invalid_scope: invalid scope

`scope` の形式が異なっています。
[server/src/constants/scope.ts](https://github.com/saitamau-maximum/id/blob/main/workspaces/server/src/constants/scope.ts) の `SCOPES_BY_ID` に定義されている `name` をスペース区切りで列挙してください。

### invalid_scope: there are duplicates in scopes

そのまんまですが、指定されている `scope` に重複があります。
重複を取り除いてください。

### invalid_scope: non-registered scope(s): foo, bar, ...

`foo`, `bar`, ... は IdP システム上で設定されている以上の権限を要求しています。
OAuth アプリ管理画面で、 scope の設定を更新してください。

### invalid_scope: there must be at least one scope specified

ほぼ起きないはずですが、 (IdP で設定されている) かつ (`scope` で定義されている) ようなものが存在しないことを表します。
クエリパラメータや IdP システム上での scope 設定を見直してください。

### access_denied: The user denied the request

Resource Owner が認可しなかったことを表しています。

### server_error

サーバーエラーが発生したみたいです。
再度試してください。

## Access Token Endpoint

