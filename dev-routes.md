# 開発時に便利な Routes

Server 側のパスです。
つまり、 `http://localhost:8787` とかをパスの前につけてください。

## `/dev/cron`

Cron Trigger をテストできます。

## `/dev/oauth/:clientId/:clientSecret`

`:clientId`, `:clientSecret` は適宜書き換えてください。

指定した ClientId, ClientSecret で OAuth Flow に入ります。
つまり、 `http://localhost:8787/oauth/authorize?foo=bar` にリダイレクトされます。

`response_type`, `client_id`, `redirect_uri` 以外のクエリパラメータを指定すると、それを Authorization Endpoint に横流しできます。

設定から `/dev/oauth/:clientId/:clientSecret/callback` を Callback URL として指定しておいてください。
Token Response が得られます。
