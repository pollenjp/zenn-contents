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
2026-12-04 時点の op-reason v0.9.1 の話 (2026-12-07 に WSL の承認範囲の記述と図を実測に合わせて修正)。1Password の動きは公式文書と実測による。どちらもこの先変わるかもしれない。
:::

## TL;DR

- 1Password の承認の画面からは、何を理由にどのアイテムを読むのかが分からない。しかも同じ端末の 2 回目は、承認の画面が出ない
- op-reason は、呼ぶたびに理由 (`--reason`) を必須にして、承認の画面の横に、理由・呼び手・読む `op://` の参照を並べたウィンドウを出す
- 1 回の許可は、その 1 回の呼び出しにだけ効く。呼び出しは全部記録に残る
- SSH の鍵も、1Password の SSH agent の前の中継が、呼び出しごとに聞く
- **ウィンドウが見せるのは事実で証明ではないので、「op-reason のウィンドウが出ていない承認の画面は拒否する」が決まり**

https://github.com/pollenjp/op-reason

## 作った理由

1 つ目は、何を理由に、どのアイテムを読むのかが分からないこと。エージェントが問い合わせると、1Password のアプリが承認の画面を出す。でも画面に出るのはアカウントの表示名とプロセスの名前で、Windows では、どのプロセスが頼んでも「WindowsTerminal」としか出なかった。頼んだのが人かエージェントかも分からない。それを調べて、表示したかった。

2 つ目の前に、`op` を軽く紹介しておく。`op` は 1Password の CLI で、端末からアイテムを読み書きできる。アプリと連携させると、呼んだときに承認の画面が出て、許可すると値が返る。続けて同じ端末で 2 回目を呼ぶと、画面が出ないまま値が返る。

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

理由が無いと、ウィンドウも承認の画面も出さず終了コード 2 で断る (人が打つときも)。ただ人が自分で打つなら目的は明確なので、op-reason を通さず `op` (WSL では `op.exe`) を直に打つのを勧めている (自分で打った画面だと分かる)。

![op-reason のウィンドウの略図と、真ん中に出る 1Password の承認の画面](/images/2026-12-02-op-reason-1password-cli/window.png)

ウィンドウには理由を大きく、下に呼び手 (Claude Code と PID、または人)・repository と branch・ディレクトリ・コマンド・読む `op://` の参照を並べた。許可や拒否のボタンはあえて置かず、決めるのは 1Password の画面で、ウィンドウはそのための事実を並べるだけ。なので **ウィンドウが出ていない承認の画面は拒否する**。

読む参照は、引数・`op inject` のテンプレート・`op run` の env ファイルから集める。`op item get <名前>` のように名前で指すアイテムはコマンドの文字でしか分からないし、シークレットはもちろん出さない。

## 承認・記録・手引き

![アニメーション: 同じ WSL セッション内 (tmux の別ペイン) の 2 回目 (op だけと op-reason)](/images/2026-12-02-op-reason-1password-cli/anim-approval.gif)

1 回の許可はその 1 回限りなので、承認の画面は呼び出しの数だけ出る。そのためエージェント向け手引き (`op-reason --skill` の SKILL.md) で、要るものを少ない呼び出しにまとめるよう頼んでいる。

記録は JSON Lines で、`op-reason-log` で表にして見られる。1Password のアプリにも CLI の活動の記録はあるが、理由は入らないので、理由・呼び手・読む参照・結果まで残すようにした。シークレットと token は書かない。

手引きには「拒否や時間切れのあとは打ち直さずユーザーに聞く」とも書いた。打ち直すたびに画面がまた出て、何度も見せられた人は中身を読まず許可するようになり、ウィンドウの無い画面は拒否する決まりが守れなくなるから。

## SSH の鍵

1Password の SSH agent の承認画面にはアプリと鍵しか出ない。「設定 → 開発者」の「新しいものごとに承認を求める」がアプリやターミナルのタブごとなら 1 度の許可でロックまで後の署名が全部通り、リクエストごとなら署名のたびに画面が出る。ansible だとタスクとホストごとに新しくつなぐので、1 回で何十回も出る。

![ssh・git・ansible は op-reason の中継を通り、署名だけが op-reason のウィンドウで決まるのを待つ](/images/2026-12-02-op-reason-1password-cli/relay.png)

そこで `op-reason.exe --ssh-agent` を中継として前に立て、1 回の `git push`、1 回の ansible の実行といった呼び出しごとに、op-reason のウィンドウで聞くようにした (既定の `per-call`)。1Password には呼び出しの区別が付かないので、ここだけは op-reason のウィンドウで決める。

![アニメーション: SSH の中継が呼び出しごとに聞く](/images/2026-12-02-op-reason-1password-cli/anim-relay.gif)

ansible のように署名が続く使い方には、この組み合わせを勧めている。

- op-reason: 設定ウィンドウの「SSH の中継」の「モード」は、既定の `per-call` のまま
- 1Password: 「新しいものごとに承認を求める」を「アプリケーションおよびターミナルセッション」に (「アプリケーション」だと、中継と同じ端末のプログラムから直につなぐ ssh が確認なしで通る)
- WSL の ansible: `ansible_ssh_executable=op-reason-ssh` にして、理由は `OPREASON_SSH_REASON` で渡す

これで 1 回の ansible にウィンドウは 1 つで済むようにした。答えは既定で 60 分効く (設定ウィンドウで変えられる)。1Password を「リクエスト」にしている人向けに、署名のたびに 1Password の画面で決める `show-only` も用意した。

## 裏の仕組み

1Password の文書によると、承認は session credential で見分け、Windows では CLI を呼び出した親プロセスの PID と起動時刻から作る。狙いは承認を 1 端末に絞ること。承認は 10 分使わなければ切れ (使うたびに延びる)、最長 12 時間、ロックすると全部消える。

![端末 A の 2 回目は画面なしで、別の端末 B では画面がまた出るシーケンス図](/images/2026-12-02-op-reason-1password-cli/second-call-seq.png)

つまり承認は `op` を起こした親に付き、同じ親からの 2 回目は画面が出ない。WSL は Linux の CLI が Windows アプリと連携できず `op.exe` を呼ぶ。別々に開いた WSL 端末どうしは親 (`wsl.exe`) が別で漏れないが、同一 WSL セッション内の後続呼び出し・サブシェル・AI エージェント (Linux 側でサブシェルを挟んでも親の `wsl.exe` は同じ) や、tmux・herdr・systemd 配下など親 (`wsl.exe` / `wslhost.exe`) を共有するペイン間では引き継がれる。

そこで op-reason は WSL からを含め、呼ぶたびに Windows で新しい `op-reason.exe` を起こし、その子で `op.exe` を実行し、終了後に `op.exe signout --all` で閉じるようにした。

## 入れ方と限界

GitHub の Release に Linux の静的バイナリ (x86_64・aarch64) と Windows の zip がある。WSL なら両方を同じ版で入れる。Nix なら `nix profile install github:pollenjp/op-reason`。Windows 側には CLI 連携を入れた 1Password アプリと `op.exe` も要る。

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
