---
title: "op-reason を作ってみた — AI エージェントの 1Password CLI と SSH の鍵に、理由と承認を 1 回ずつ付ける"
emoji: "🔑"
type: "tech"
topics: ["1password", "wsl", "claudecode", "ssh", "windows"]
published: true
---

:::message
op-reason は、筆者が自作した 1Password CLI を包むツールで、1Password の公式のものではない (1Password は AgileBits Inc. の商標)。
:::

## はじめに

Claude Code のような AI エージェントに 1Password CLI (`op`) を使わせるにあたって、気になることが 2 つあったので、1Password の手前に置く wrapper、op-reason を作った。その中身を、ざっくり紹介する。同じ話を、約 27 分の解説動画にもした。

https://www.youtube.com/watch?v=EESn0LvTvO0

:::message
2026-12-04 時点の op-reason v0.9.1 の話。1Password の動きは公式の文書による。どちらもこの先変わるかもしれない。
:::

## TL;DR

- 1Password の承認の画面からは、何を理由にどのアイテムを読むのかが分からない。しかも同じ端末の 2 回目は、承認の画面が出ない
- op-reason は、呼ぶたびに理由 (`--reason`) を必須にして、承認の画面の横に、理由・呼び手・読む `op://` の参照を並べたウィンドウを出す
- 1 回の許可は、その 1 回の呼び出しにだけ効く。呼び出しは全部記録に残る
- SSH の鍵も、1Password の SSH agent の前の中継が、呼び出しごとに聞く
- **ウィンドウが見せるのは事実で証明ではないので、「op-reason のウィンドウが出ていない承認の画面は拒否する」が決まり**

## 作った理由

1 つ目は、何を理由に、どのアイテムを読むのかが分からないこと。エージェントが問い合わせると、1Password のアプリが承認の画面を出す。でも画面に出るのはアカウントの表示名とプロセスの名前で、Windows では、どのプロセスが頼んでも「WindowsTerminal」としか出なかった。頼んだのが人かエージェントかも分からない。それを調べて、表示したかった。

2 つ目の前に、`op` を軽く紹介しておく。`op` は 1Password の CLI で、端末から 1Password のアイテムを読み書きできる。デスクトップアプリと連携させると、呼んだときに承認の画面が出て、許可すると値が返る。続けて同じ端末で 2 回目を呼ぶと、今度は画面が出ないまま値が返る。

これを Claude Code や Codex、Antigravity のような coding agent に使わせると、人が 1 度でも許可したら、そのあとの作業は確認なしで 1Password にアクセスできてしまう。これが 2 つ目の理由。1Password の SSH agent も同じで、既定の設定だと、1 度承認すれば 1Password がロックするまで、同じアプリが同じ鍵を確認なしで使える。

## op-reason でできること

![アニメーション: 1 回の呼び出しの流れ](/images/2026-12-02-op-reason-1password-cli/anim-call.gif)

- **理由とウィンドウ**: 理由・呼び手・読むアイテムの参照を並べたウィンドウを、承認の画面と一緒に出す
- **承認を 1 回ずつ**: 2 回目にもまたウィンドウと承認の画面が出る
- **SSH の中継・記録**: SSH の鍵も中継が呼び出しごとに聞く。呼び出しは全部記録に残る

op-reason は [GitHub で公開している](https://github.com/pollenjp/op-reason) ので、気になった人はダウンロードして使ってみてほしい。ここからは細かい仕様を見ていく。

## 理由とウィンドウ

```sh
op --reason "staging の VM を作るのに Proxmox の API の token を読む" read "op://Private/proxmox/token"
```

理由が無いと、ウィンドウも承認の画面も出す前に、終了コード 2 で断る (人が打つときも)。ただ人が自分で打つなら目的ははっきりしているので、op-reason を通さず `op` (WSL では `op.exe`) を直に打つのを勧めている (その承認の画面は自分で打ったと分かる)。

![op-reason のウィンドウの略図と、真ん中に出る 1Password の承認の画面](/images/2026-12-02-op-reason-1password-cli/window.png)

ウィンドウには、理由を大きく、その下に呼び手 (Claude Code とその PID、または人)・repository と branch・ディレクトリ・コマンド・読む `op://` の参照を並べた。許可や拒否のボタンは、あえて置いていない。決めるのは 1Password の画面で、ウィンドウはそのための事実を並べるだけ。なので **ウィンドウが出ていない承認の画面は拒否する**。

読む参照は、引数・`op inject` のテンプレート・`op run` の env ファイルから集める。`op item get <名前>` のように名前で指すアイテムはコマンドの文字でしか分からないし、シークレットはもちろん出さない。

## 承認・記録・手引き

![アニメーション: 端末 2 の呼び出し (op だけと op-reason)](/images/2026-12-02-op-reason-1password-cli/anim-approval.gif)

1 回の許可がその 1 回にだけ効く分、承認の画面は呼び出しの数だけ出る。なのでエージェント向けの手引き (`op-reason --skill` で読める SKILL.md) で、要るものを少ない呼び出しにまとめるよう頼んでいる。

記録は JSON Lines で、`op-reason-log` で表にして見られる。1Password のアプリにも CLI の活動の記録はあるが、理由は入らないので、理由・呼び手・読む参照・結果まで残すようにした。シークレットと token は書かない。

手引きには「拒否や時間切れのあとは打ち直さず、ユーザーに聞く」とも書いた。打ち直すたびに承認の画面がまた出て、何度も見せられた人は中身を読まずに許可するようになり、ウィンドウの出ていない画面は拒否する、という決まりが守れなくなるから。

## SSH の鍵

1Password の SSH agent の承認の画面には、アプリと鍵しか出ない。承認を覚える単位は「設定 → 開発者」の「新しいものごとに承認を求める」で選び、アプリごとやターミナルのタブごとなら 1 度の許可でロックまで後の署名が全部通り、リクエストごとなら署名のたびに画面が出て、この設定で ansible を流すと、タスクとホストごとに新しくつなぐので 1 回の実行で何十回も出る。

![ssh・git・ansible は op-reason の中継を通り、署名だけが op-reason のウィンドウで決まるのを待つ](/images/2026-12-02-op-reason-1password-cli/relay.png)

そこで `op-reason.exe --ssh-agent` を中継として前に立て、1 回の `git push`、1 回の ansible の実行といった呼び出しごとに、op-reason のウィンドウで聞くようにした (既定の `per-call`)。1Password には呼び出しの区別が付かないので、ここだけは op-reason のウィンドウで決める。

![アニメーション: SSH の中継が呼び出しごとに聞く](/images/2026-12-02-op-reason-1password-cli/anim-relay.gif)

ansible のように署名が続く使い方には、この組み合わせを勧めている。

- op-reason: 設定ウィンドウの「SSH の中継」の「モード」は、既定の `per-call` のまま
- 1Password: 「新しいものごとに承認を求める」を「アプリケーションおよびターミナルセッション」に (「アプリケーション」だと、中継と同じ端末のプログラムから直につなぐ ssh が確認なしで通る)
- WSL の ansible: `ansible_ssh_executable=op-reason-ssh` にして、理由は `OPREASON_SSH_REASON` で渡す

これで 1 回の ansible の実行に、ウィンドウは 1 つで済むようにした。答えは既定で 60 分効く (設定ウィンドウで変えられる)。1Password を「リクエスト」にしている人には、署名のたびに 1Password の画面で決める `show-only` も用意した。

## 裏の仕組み

呼び出しごとに承認を出すには、承認がどこに結ばれるかを知る必要があった。1Password の文書によると、承認は session credential という印で見分け、Windows ではそれを CLI を呼び出したプロセスの PID と起動時刻から作る。狙いは承認を 1 つの端末に絞ること。承認は 10 分使わなければ切れ (使うたびに延びる)、長くても 12 時間、アプリをロックすると全部消える。

![端末 A の 2 回目は画面なしで値が出て、別の端末 B では画面がまた出るシーケンス図](/images/2026-12-02-op-reason-1password-cli/second-call-seq.png)

つまり承認は `op` を起こした親に付き、同じ親から起こした 2 回目は画面が出ない。どれが同じ親になるかはエージェントの作りや使い方で変わるので、op-reason は呼ぶたびに Windows で新しい `op-reason.exe` を起こし、その子として `op.exe` を起こして、終わったら `op.exe signout --all` で閉じるようにした。WSL からの呼び出しも、Windows の新しい `op-reason.exe` に渡している (Linux 側の CLI はデスクトップアプリと連携できず、WSL のどの `op.exe` も同じ wslhost の子で、承認が端末をまたぐため)。

## 入れ方と限界

GitHub の Release に、Linux の静的な実行ファイル (x86_64・aarch64) と Windows の zip がある。WSL で使うなら両方を同じ版で入れる。Nix なら `nix profile install github:pollenjp/op-reason`。Windows 側には、CLI との連携を入れた 1Password のデスクトップアプリと `op.exe` も要る。

限界もある。

- `op-reason.exe` にはコード署名を付けていない。個人で開発しているからで、コードの問題でも技術的な限界でもない。ただそのせいで Smart App Control に止められることはあり、そのときは PowerShell の入口が代わりに働く
- ウィンドウが見せるのは事実で証明ではない。同じアカウントで動くプログラムなら、事実を偽ることも、`op.exe` を直に打つこともできてしまう
- 名前で見分けられる呼び手は、今は Claude Code だけで、Codex や Antigravity の呼び出しはウィンドウでは人として出る。ほかの coding agent にも、今後対応する予定

## おわりに

作るときに大事にしたのは、承認する前に何のための依頼かが分かること、1 回の許可が後の呼び出しに届かないこと、後から全部の呼び出しを見返せること。

AI のエージェントにシークレットを扱わせるなら、自分の環境の承認がどの単位で効いているのかを、一度確かめておくとよいでしょう。

もし誤っているところがありましたらごめんなさい。コメントで教えてもらえると助かります。

## 参考

- [op-reason (GitHub)](https://github.com/pollenjp/op-reason)・[README (日本語)](https://github.com/pollenjp/op-reason/blob/main/README.ja.md)
- [How op-reason works (docs/architecture/README.md)](https://github.com/pollenjp/op-reason/blob/main/docs/architecture/README.md)
- [op-reason の設計 (1.2 節)](https://github.com/pollenjp/op-reason/blob/main/docs/superpowers/specs/2026-11-15-op-reason-design.md)
- [1Password app integration security](https://www.1password.dev/cli/app-integration-security/)
- [Use the 1Password desktop app to sign in to 1Password CLI](https://www.1password.dev/cli/app-integration/)
- [Authorize SSH requests with 1Password](https://www.1password.dev/ssh/agent/authorization/)
- [About 1Password SSH Agent security](https://www.1password.dev/ssh/agent/security/)
