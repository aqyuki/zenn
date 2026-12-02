---
title: "Go runtime - スケジューラについて読み解いてみる"
emoji: "✨️"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["go"]
published: true
---

:::message
この記事は[Go Advent Calendar 2026](https://qiita.com/advent-calendar/2026/go) 2日目の記事です。
:::

## はじめに

みなさんどうも、しろねです。

Goは並行処理機構としてGoroutineを提供しており、GoランタイムがGoroutineのスケジューリングを担っています。普段のコーディングにおいて、Goroutineがどのようにスケジューリングされるかを意識して実装している人は少ないと思います。ですが、実際にGoランタイムの実装を読み解いていくと、「おもしろいことをしているな。」と感じたため、読み解く中で分かった知見や感想などを記事としてまとめていこうと思います。

## 注意

本記事は、[golang/go](https://github.com/golang/go)における、調査時点での最新コミット、[0351fe5](https://github.com/golang/go/commit/0351fe5c9795a37afd08c3c7568abd3186c629b4)を対象に、darwin/arm64環境の実装を調査しまとめました。
Goランタイムの内部実装、特にアセンブリで書かれている部分に関してはアーキテクチャやOSによる差異が大きく、Goがサポートしているすべての環境において同一の実装になっていることは確認していないためご注意ください。

## Goの並行処理モデルとスケジューラー

GoroutineはN:Mスレッドモデルを採用しており、N個のGoroutineをM個のOSスレッド上で実行するという形態を取っています。この際に、「GoroutineをどのOSスレッドに配置して実行させるのか」を管理するのがスケジューラーです。

## GMPモデル

Goのスケジューラーを読み解いていくうえで重要となる概念の一つにGMPモデルがあります。GはGoroutine、MはOSスレッド、PはGoランタイムにおけるコード実行権やリソースを表しており、これらを動的に対応付けることで、多くのGoroutineをOSスレッド上で効率的に実行します。また、スケジューリングに必要なリソースの一部をPごとに分散させることで、共有リソースでのロック競合を抑制しています。GoランタイムにおいてはMがGorutineを実行するにはPを所有している必要があります。ただし、Goroutineがシステムコール中であるといった場面ではMにPが紐づいていないケースが存在します。

## 分散スケジューラー

Goのスケジューラーは、各Mが自律的に実行可能なGoroutineを探し出して実行する、**分散スケジューラー**として実装されています。前述の通り、スケジューリングに必要な一部のリソースはPごとに分散されています。これによって、スケジューリングに共有リソースへのアクセスを減らし、ロック競合を最小化して、スケーラビリティを確保しています。
Goのスケジューラーが中央集権的なアプローチを取らなかった理由として、`src/runtime/proc.go`のコメントに以下のように書かれています。

> 1.  Centralize all scheduler state (would inhibit scalability).

中央集権的なアプローチを取る場合、CPUの並列性を最大限に活用することが難しく、スケーラビリティが損なわれてしまいます。しかし、Goのスケジューラーはマシンの並列性を最大限に活用しスケーラビリティを確保しつつ、不要なMを休止させてCPUリソースや電力消費を節約させることが求められます。そのため、スケーラビリティが損なわれる中央集権的なアプローチはGoのスケジューラーに採用されませんでした。

一方で、マシンの並列性を最大限に活用しながらMの最適な管理を行うのは、以下に示す2つの課題から、難易度が高くなっています。

- スケジューラーの状態は意図的に分散されており、ファストパス（頻繁に実行される経路）において、スケジューラー全体の状態に基づく判断ができないこと。
- 適切なMの管理を行うには、将来のタスク投入を予想しなければならないこと。

これらの課題に対して、Goのスケジューラーはspinning Mの活用やMのpark/unparkによって対応しています。これらの概要については後述します。

## スケジューリングの流れ

まず、Mが新しいGoroutineを実行し、そのGoroutineが最後まで実行される場合を見てみます。

```mermaid
flowchart LR
  schedule --> execute
  execute --> gogo
  gogo --> G
  G -.->|実行終了後に戻る| goexit
  goexit --> goexit1
  goexit1 --> mcall
  mcall --> goexit0
  goexit0 --> schedule
```

`schedule`は`findRunnable`を呼び出して、実行可能なGoroutineを探します。実行可能なGoroutineが見つかった場合は、そのGを利用して`execute`を呼び出します。
`execute`は渡されたGの状態を`_Grunning`に変更した後、`gogo`を呼び出します。
`gogo`は実行コンテキストを設定した後に実行対象のGoroutineに制御を移します。
Goroutineの処理終了後、`goexit`に入り、そこから`goexit1`が呼び出されます。
そして`goexit1`から`mcall`経由で`goexit0`が呼び出され、`goexit0`の中で再度`schedule`が呼び出されるといった流れになっています。

## 戻らないスケジューラー

先程の図を見て、「Goroutineの処理が終わったら、`gogo`の呼び出し元に戻るのでは？」と思われたかもしれません。
そこで、arm64の`gogo`の実装、および`gogo`が呼び出している`gogo<>`の実装を確認してみます。すると`gogo<>`の実装には、以下のようなものがあることに気づきます。

```asm:asm_arm64.s
	MOVD	gobuf_lr(R5), LR
	// ...
	MOVD	gobuf_pc(R5), R6
	B	(R6)
```

ここでは、`gobuf_lr(R5)`の内容を`LR`レジスタに設定しているのが分かります。 そして`gobuf_pc(R5)`の内容を`R6`レジスタに入れて、`B`命令により`R6`レジスタの指すアドレスにジャンプしているのが分かります。`LR`レジスタは、`RET`命令などで呼び出し元へと戻る際のアドレスを格納しているレジスタです。そして、`gogo<>`の内部では、その値を`gobuf_lr(R5)`の内容に上書きしています。`B`命令は、`LR`レジスタを自動で書き換えないため、Gは処理終了後に設定された`LR`のアドレスへと戻っているわけです。

なお、`gobuf_lr(R5)`に対応する`g.sched.lr`は、Goroutineの作成時に設定されます。Goroutineが作成された際に`gobufSetGoexit`が呼び出され、その内部で`g.sched.pc`に`abi.FuncPCABI0(goexit)+sys.PCQuantum`が設定されます。その後、`gostartcallfn`が呼び出され、`g.sched.pc`が`g.sched.lr`に設定されます。

## Goroutineの状態遷移

スケジューラーの動作を詳しく説明する前にGoroutineが取りうる状態について簡単にまとめておきます。

| 状態         | 意味                                                                                                |
| ------------ | --------------------------------------------------------------------------------------------------- |
| `_Gdead`     | 未使用のGoroutine。実行を終えたGoroutineや、再利用に向けて初期化中のGoroutineがこの状態になります。 |
| `_Grunnable` | 実行可能になり、実行を待っているGoroutine。                                                         |
| `_Grunning`  | Mに割り当てられ、Goコードを実行できる状態のGoroutine。                                              |
| `_Gwaiting`  | チャネルなど、ランタイム内で何らかのイベントを待っているGoroutine。                                 |
| `_Gsyscall`  | システムコール中のGoroutine。Mとの関連付けは続き、そのMにPが結び付いたままの場合もあります。        |

状態変化を図で表すと、以下のようになります。

![](/images/go-runtime-scheduler/g-life-cycle.png)

## 実行可能なGoroutineの管理

実行可能になったGは、Run Queueに入ってスケジューリングされるのを待ちます。GoのスケジューラーにはPごとに固有のLocal Run Queueとスケジューラー全体で利用するGlobal Run Queueの２つのRun Queueが存在します。通常のLocal Run QueueからからGを取得する場合では、排他ロックを取得する必要がないため、スケジューラ全体の並行性が向上しています。

プログラム中で作成されたGは、通常`runqput`を通してPの`runnext`もしくは Local Run Queueに追加されます。`runnext`にGがすでに入っている場合、`runnext`に入っていたGがLocal Run Queueに押し出され、新たに追加されたGが`runnext`に保存されます。Local Run Queueには最大で256個までのGを保存することができます。ただし、それ以上にGを追加しようとすると、キューの先頭半分の要素と、追加しようとしたG、もしくは`runnext`から押し出されたGをまとめてGlobal Run Queueに移動します。そして、Local Run Queueで仕事を見つけることができなかったMがGlobal Run Queueを確認し、Gが存在する場合はGlobal Run QueueからGを取り出して1つを実行対象とし、複数取得できた場合の残りは、Local Run Queueに追加します。

## 実行可能なGoroutineの探索

Goのランタイムにおいて、実行可能なGが存在する可能性がある場所は、Local Run QueueやGlobal Run Queueに限りません。例えば、別のPのLocal Run QueueにGが残っているかもしれません。I/O待機を終えたGがnetpollにある可能性もあります。そのため、実際にGを探索する`findRunnable`は、以下の順番でGが存在する可能性のある箇所を確認していきます。

```mermaid
flowchart TD
  timers["自分のPのタイマーを処理"] --> special["Trace Reader・GC Mark Workerの候補を確認"]
  special --> fair["条件を満たせばGlobal Run Queueから1つ取得"]
  fair --> local["Local Run Queue"]
  local --> globalq["Global Run Queueを確認"]
  globalq --> poll["netpollを確認"]
  poll --> steal["条件を満たせばWork Stealing"]
  steal --> gc["GC Mark Workerを確認"]
  gc --> idle["Pを手放す経路へ"]
```

### スケジューリングの公平性を確保する

Local Run Queueに大量のGが入っていると、Global Run Queueに入ったGが、いつまでも実行されない可能性があります。公平なスケジューリングを実現するために、`findRunnable`は定期的にLocal Run Queueよりも先にGlobal Run Queueを確認します。その際にGlobal Run QueueにGが入っている場合は、Global Run QueueからGを1つ取り出して実行します。

```go:proc.go
if pp.schedtick%61 == 0 && !sched.runq.empty() {
	lock(&sched.lock)
	gp := globrunqget()
	unlock(&sched.lock)
	if gp != nil {
		return gp, false, false
	}
}
```

### タイマー

期限切れのタイマーが存在する場合は、`findRunnable`によるスケジューリング中にタイマーに紐付けられた処理を実行します。例えば、タイマーが完了するまで待機していたGをRun Queueに追加する処理などが挙げられます。

### netpoll

`findRunnable`は、「I/O待機中のGがいる」などの条件を満たすと、Work Stealingの前に`netpoll(0)`を呼び出します。ここでは待機せず、I/O待機を解除できるGがあるかを確認します。
仕事が見つからなかった場合は、MがPを手放した後に`netpoll`でI/Oイベントや次のタイマー期限を待つこともあります。

### Work Stealing

現在のPのLocal Run QueueにGが存在しなくても、他のPのLocal Run QueueにはGが入っている可能性があります。その場合`stealWork`は、他のPを確認してGを取得できないか試します。また、Local Run Queueに入っているG以外にも`runnext`という特殊な枠に入っているGや他Pのタイマーなども確認します。こうすることで仮に特定のPのLocal Run Queueに大量のGが入っていたとしても、負荷の偏りを緩和できます。

### GC Mark Worker

GCがマークフェーズの場合、ユーザーコードを実行するGだけでなく、GCのタスクを実行するGもスケジューリングされます。
GCによるマークが許可されている場合、他のGをスケジューリングする前に、GCのタスクをスケジューリングできないか確認します。また、他の箇所を一通り確認しても実行可能なGが見つからなかった場合、優先度の低いGCタスクをスケジューリングできないか確認するようになっています。

## Mの管理

これまでの章で解説した通り、実行可能なGは、PごとのLocal Run QueueやGlobal Run Queue、netpollなど様々な場所に分散して存在します。仮に、実行可能なGを見つけることのできなかった全てのMがGを見つけるまで探し続けると、CPUのリソースが無駄になってしまいます。そのためランタイムは、投入されたGが適切にスケジューリングされるよう、必要な数のMを待機させつつ、不要なMは休止させるといったMの制御を行っています。

### Spinning M

`spinning`とはMの状態の一つで、実行可能なGを見つけられず、他のPのLocal Run Queueやタイマーなどから実行可能なGを探しているMの状態を表します。ランタイムはM自身の`spinning`というフラグで個々のMの状態を管理し、`runtime.sched.nmspinning`でspinning中のMの数を管理しています。仮に`findRunnable`内で新しくspinningになろうとしたMがあったとしても、その数が一定以上になった場合は、spinningになるのを阻害して過剰なMがCPUを使い続けないようにしています。

ランタイムによってGが実行可能になると、Run Queueへの追加時に`wakep`が呼ばれることがあります。`wakep`は、spinning Mの数が0個かつMに割り当てるPを確保できた場合に、Mを起動します。また、spinningだったMが新しくGを発見しspinningを解除する場合にも、`wakep`を呼び出します。これにより、Run Queueに投入したGがいつまでもスケジューリングされないという事態を防いでいます。

### Mのparkとunpark

`findRunnable`内で実行可能なGを見つけることができなかった場合、Mは自分自身からPを切り離します。その後、再度実行可能なGが存在しないかを確認し、それでも実行可能なGを見つけることができなかった場合はMは自身をpark（休止）させます。
parkしたMは起床通知が届くまでOS側の機能を利用して休止するためCPUの利用も抑えられます。Mがunpark（起床）する際にはPと紐付けられたうえで再度実行可能なGの探索を行います。

### 実行可能なGoroutineの見落としを防ぐ（Delicate Dance）

`findRunnable`において、MからPを切り離した際に切り離し前のMがspinningだった場合は、Pの切り離し後にスナップショットを用いて実行可能なGが存在しないかを再度確認しています。これはspinning Mの休止とGのRun Queueへの追加が競合した場合にGが実行されない事態を防ぐための処理です。

P解放後に実行可能なGが存在しないかを確認しない場合において、Mのspinning解除とLocal Run Queueへの追加が競合するとどうなるでしょうか？それを表したのが下の図になります。

```mermaid
sequenceDiagram
  participant A as 探索側のM
  participant B as 投入側のM

  Note over A,B: P解放後にGの探索を行わない場合

  A ->> A: 実行可能なGが存在しない
  B ->> B: GをLocal Run Queueに投入
  B ->> B: nmspinningを確認（nmspinning=1）
  Note right of B: nmspinning=1なので新しいMを起こさない
  A ->> A: Pを手放しnmspinningを減らす（nmspinning=0）

  Note over A,B: 投入されたGを探すMが存在せず、<br/>スケジューリングされない
```

このように、spinningの解除とGの投入が競合すると、**「実行可能なGがあるにもかかわらず、Mが休止しておりGがスケジューリングされない」** 状態に陥ります。これを防ぐために、`findRunnable`ではPを解放し、`nmspinning`を減らした後に、再度実行可能なGが存在しないかを確認しています。ただし、この段階でGを見つけたとしても、MはPを解放しているためそのままでは実行することができません。そのため、Mはidle P ListからPを取得できないか確かめます。ここでPを取得できた場合は、そのまま実行に移るか、再度探索を最初からやり直します。一方でPが取得できないケースも起こり得ます。その場合は、`runtime.sched.needspinning`フラグを立て、後続のMが実行可能なGがあるにもかかわらず、Mをparkさせないようにしています。後続の非spinning Mは`needspinning`を確認し、このフラグが立っている場合は、Pの解放を行わずにspinning状態へと移行し、実行可能なGの探索を再度実施します。

## sysmon

Goのスケジューラーにおいて、個々のMが行うスケジューリングと同じくらい重要な役割を担っているのが、`sysmon`です。`sysmon`は、Pを必要としないMの上で実行されます。Pを必要としないため、他の全てのPが使用中、あるいは停止中であっても動作し続けます。一方で、writebarrierを必要とする処理が行えないなどの制約があります。

`sysmon`の役割としては、「長く実行されているGにプリエンプション要求を出す」、「システムコール中のGからPを回収する」、「長時間確認されていないnetpollを確認する」、「時間ベースのGCを起動する」などがあります。また、`sysmon`自体も実行の必要性が薄いと判断した場合は、自身を休止してCPUリソースを消費しないようにします。

### Gへのプリエンプション要求

同一のタイムスライスを共有するGが長時間実行されている場合など、プリエンプション要求を行う条件を満たしたG、およびMに対してプリエンプション要求を行います。これによって特定のGがCPUを長時間占有することを防ぎ、公平なスケジューリングを実現しています。ただし、`sysmon`が行うのはGとMへのプリエンプション要求だけであり、実際のプリエンプション処理は関数実行時のスタックチェックやセーフポイントで行われます。

### システムコール中のPの回収

`sysmon`は、`_Prunning`のPに紐づくGが`_Gsyscall`の場合、Pを回収する条件を満たすか確認します。回収したPを別のMが使えるようにすることで、システムコールの終了を待たずに他のGの実行を進められます。

### netpollの確認

`netpoll`の最終ポーリング時刻を確認し、最終ポーリング時刻から10ms経過しており、なおかつ条件を満たしている場合は、その時点でI/O待機状態を解除可能なGをnetpollから取り出し、Run Queueに追加します。これにより、I/O待機を解除できるGがいつまでもnetpollに残存することを防いでいます。

### 時間ベースGCの起動

時間ベースの強制GCを起動する必要がある場合、GCタスクをRun Queueに追加します。

## まとめ

普段はGoproutineがどの用にスケジューリングされているのかを意識しませんが、実際にソースコードを読んでみると、かなり面白いことをしていると感じました。特に、実行コンテキストを変更することで、Goroutine終了後に`goexit`内へと戻るようにしている箇所は、ソースコードを読んでいる際に思わず声が出てしまいました。Goのスケジューラーを読む中で、Goランタイムの内部構造やGoroutineの状態遷移などGoの理解度を深めることにも繋がったため、読んで読んでみてよかったと思います。
ほとんど調査記録のような記事となってしまいましたが、最後まで読んでくださりありがとうございました。

明日は[@SRAUFactory](https://qiita.com/SRAUFactory)さんの **「Qiita連携を外部依存ゼロのGoバイナリに置き換えてサプライチェーン攻撃に備えた」** です。他の参加者の記事は[こちら](https://qiita.com/advent-calendar/2026/go)から読めます。引き続きGo Advent Calendar 2026をお楽しみください。

## Special Thanks

前日にいきなりレビューを依頼しても快く引き受けてくれた[Colk](https://x.com/Colk__)と、私がGoランタイムに興味を持つきっかけとなった[Goでの並行処理を徹底解剖！](https://zenn.dev/hsaki/books/golang-concurrency)の著者である[さき(H.Saki)氏](https://x.com/saki_engineer)に最大限の感謝を示したいと思います。
本当にありがとうございました！
