## Markdown cheat sheet
`m` って押すと出てくる

## コメント投稿時のショートカット
ボタン押さなくても、コメント書いた後に `command + Enter` で投稿できる。

## [hub](https://github.com/github/hub)コマンド
### PullRequest
HEAD(mamebro:show-follow-brother-entries) から BASE(mamebro:develop)
へPullRequest
```
hub pull-request -b mamebro:develop -h mamebro:show-follow-brother-entries
```

## GitHubAPI
### api.github.com
二段階認証設定した後に、curlなどでhooksのeventを編集する。


https://github.com/settings/applications#personal-access-tokens で
アクセストークンをGETしてくる。

その後、APIを叩いてidを取得。
```
curl -u <token>:x-oauth-basic https://api.github.com/reposmamebro/mameblo/hooks
```

curlでissue_commentなどを設定する。hooks/#{id}を叩く。
```
curl -u <token>:x-oauth-basic https://api.github.com/repos/mamebro/mameblo/hooks/146800 -X PATCH -d '{ "add_events": ["issue_comment", "issues", "pull_request_review_comment", "commit_comment"] }'
```
