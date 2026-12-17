---
title: "今年使ったGo周りの技術スタック"
emoji: "✨️"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["go"]
published: true
---

:::message
この記事は[Go Advent Calendar 2026](https://qiita.com/advent-calendar/2026/go) 17日目の記事です。
:::

## はじめに

今年も残るところ2週間程度となりました。年末にやることといえば一年を振り返って来年の目標とかを考えることだと思います。
ということで、この記事では、今年一年によく使ったライブラリやツールをまとめ、使ってみた感想や来年以降も使っていきたいかということをまとめていこうと思います。
ためになるかは怪しいので休憩中の読み物として楽しんでください。

## プログラミング言語

- Go
- TypeScript
- Rust

多分去年もこんな感じだった気がしますが、一番よく書いたのはGo、次点でTypeScript、その次ぐらいにRustを書いていましたね。
TypeScriptは書くしかない場面が多いので必然的に利用回数も増えるんですが、GoとRustだとGoを使いがちですね。（完全に好み）

## Web フレームワーク

- [Echo](https://echo.labstack.com/ja/)
- [net/http](https://pkg.go.dev/net/http)

Goを学びたての時期に初めて使ったのがEchoだったのでそのまま使い続けています。
最近v5が出たらしくいろいろと使いやすくなっており、特に[RFC 9457](https://www.rfc-editor.org/info/rfc9457/)で定義されているProblem Details形式でエラーを返すエラーハンドラーをEcho側が提供するようになったのは嬉しいです。
ちなみにEchoを使うほどでもない場面ではnet/httpをそのまま使ってます。Goは標準ライブラリが厚いのでちょっとしたことであればライブラリを使わないという選択肢が取れるのも好きです。

## ORM / Query Builder

- [Bun](https://bun.uptrace.dev/)

ORMとしてはBunを利用しています。数年前に[技術記事](https://zenn.dev/wasuwa/articles/f691f589da591c)でBunを知ってからずっとBunを使い続けているのですが特に不満等はありません。
SQL風に書けるのでコードを読んだときに何をしてるのか把握しやすいことや、パフォーマンスが良いところは気に入っているので今後も使い続けると思います。
一方で[Ent](https://entgo.io/ja/)や[sqlc](https://github.com/sqlc-dev/sqlc)にも興味があるので、来年中にはどこかで使ってみたいと思います。

## ロガー

- [log/slog](https://pkg.go.dev/log/slog)
- [zap](https://github.com/uber-go/zap)
- [zerolog](https://github.com/rs/zerolog)

ロガーにはlog/slogを使うことが増えました。以前まではzapやzerologといったサードパーティのロガーを使うことが多かったのですがいろいろ使ううちに「log/slogで良くね」となったことが理由です。
また、標準ライブラリに入っているためAPIも安定しておりサードパーティ製のライブラリでもサポートしてもらいやすいというのはメリットだと思います。
なお、log/slogはパフォーマンス等に厳格な基準を設けているわけではないため引き続きロガーのパフォーマンス等にも意識を配る必要があるならzapやzerologといったサードパーティ製のロガーを利用したほうが良いです。

## エラー

- [cockroachdb/errors](https://github.com/cockroachdb/errors)

エラー処理にはcockroachdb/errorsを利用しています。Goはエラー処理を素朴なif文で書いていくしかないのですが標準ライブラリのerrorsでは力不足を感じる場面も多いのでこのライブラリを採用しています。
おそらく探せば他にもエラー関係のライブラリは見つかると思いますが現状これで十分に感じているのでしばらくはこれを使い続けると思います。

## テスト系

- [testify](https://github.com/stretchr/testify)
- [testing](https://pkg.go.dev/testing)
- [runn](https://github.com/k1LoW/runn)

単体テストや統合テスト時のテストヘルパーとしてtestifyを使うことが多いです。テストを書いていくとどうしてもテストファイルだけでものすごい数のif文を書くことになり、そうなるとテストの認知負荷が高くなってしまうためアサーションはtestifyに任せることにしています。また、APIのE2Eテストにはrunnを利用しています。YAMLでシナリオを書けばrunnが自動で実行してくれるため重宝しています。個人的にはMutation Testing（ミューテーションテスト）などにも手を出していきたいのでこのあたりは来年変わっているかもしれないです。

## モック / スタブ

- [mock](https://github.com/uber-go/mock)
- [moq](https://github.com/matryer/moq)

テスト時に利用するモックおよびスタブを生成するツールとしてmockやmoqを使っています。使用頻度としてはmockが高めです。
あまり語れるほど使っているわけではないので次に進みます。

## ユーティリティー

- [samber/lo](https://github.com/samber/lo)
- [samber/mo](https://github.com/samber/mo)

Goには三項演算子がなく、素朴に書いていくしかありません。基本的には素朴に書いていくのに抵抗がないのですが、「1行で書きたい」という場面や「三項演算子があればな」と感じる場面もあります。
samber/loではそういった場面で使えるヘルパーが多数入っているため、かゆいところに手が届くライブラリだと思います。個人的には `lo.Must` のように自分でも書けるけど書きたくないというようなヘルパーが提供されているのが助かっています。
samber/moでは、`Option`や`Result`のような型が提供されています。これを入れると本当にコードが変わるので利用するかどうかは好みが分かれますし最近は自分も使っていませんが刺さる場面と人にはとことん刺さるライブラリだと思います。

## DI

- [google/wire](https://github.com/google/wire) ※ Archived
- [goforj/wire](https://github.com/goforj/wire)

これまではgoogle/wireを利用していたのですが、去年の秋頃にアーカイブされてしまいそれ以降はgoogle/wireをフォークしたgoforj/wireを利用しています。
AIが出てきたので手書きDIに戻ってもいいなと考えたこともありましたが、なかなかうまくいかなかったためライブラリを使うことにしました。
`google/wire`や`goforj/wire`はファイルに定義した依存関係を元にDIを行うコードを自動生成するツールです。コード生成という手間はかかりますがコンパイル時に不足している依存を検知することができます。

## リンター・フォーマッター

- [golangci-lint](https://golangci-lint.run/)
- [govulncheck](https://pkg.go.dev/golang.org/x/vuln/cmd/govulncheck)
- [declscope](https://github.com/mpyw/declscope)

これをリンターとして紹介するのは反則な気もしますが、リンターおよびフォーマッターとしてgolangci-lintを利用しています。
golangci-lint自体は組み込まれたリンターを個別に呼び出しているだけですが、これを1つプロジェクトに入れておくだけでリンターとフォーマッターとして使うことができるので利用しています。
有効にしているフォーマッターやリンターはプロジェクトごとに変わるのでなんとも言えませんが…
golangci-lintに入っていないものでは、govulncheckやdeclscopeといったリンターを個別に導入しています。詳細は各ツールのREADMEを読んでください。

## API Spec

- [TypeSpec](https://typespec.io/)
- [oapi-codegen](https://github.com/oapi-codegen/oapi-codegen)

API定義としてOpenAPIを利用するのですが、流石にYAMLを人が手書きするのは辛いのでTypeSpecからOpenAPIを生成する形にしています。
また、スキーマ駆動開発を行う際にはTypeSpecから生成したOpenAPIを元にoapi-codegenで型を出力するということもやっています。
ただし、oapi-codegenが出力するコードをそのまま利用すると、ルート単位でミドルウェアを適用できなかったりするのであくまでもリクエストとレスポンスの型出力に抑えてルーティングやハンドラーの実装は自分たちで行っています。
代わりに、前述のrunnと生成したOpenAPIを用いて、定義したAPIの実装漏れやパスの間違いがないかなどは確認するようにしています。

## まとめ

一通り利用しているGo周りのライブラリ等について書けたと思います。実際にはこれ以外にも使っているものはあるのですがメジャーなものだけ今回は書き出しました。
技術スタックはチームのスキル感やこれまでの利用実績、プロジェクトの都合に大きく左右される部分ではありますが誰かの参考になったのなら幸いです。

「このあたりのライブラリは何を使っているの？」など、気になることがあれば、コメントやXでメンションしていただけると記事に追記するかもしれません。

最後まで読んでくださり、ありがとうございました。
