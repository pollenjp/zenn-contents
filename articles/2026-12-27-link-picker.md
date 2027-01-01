---
title: "link-picker を作ってみた — リンクを押すたびに、ブラウザのプロファイルと仮想デスクトップを選ぶ Windows アプリ"
emoji: "🔗"
type: "tech"
topics: ["windows", "rust", "chrome", "browser", "oss"]
published: true
---

:::message
link-picker は筆者が自作した Windows アプリで、Google・Microsoft など各ブラウザ開発元の公式ツールではない (Google Chrome は Google LLC、Microsoft Edge と Windows は Microsoft グループ企業の商標)。
:::

## はじめに

Windows の仮想デスクトップを使っていて、リンクを押したときに困ることが 2 つあったので、リンクを押すたびに開き先を選べる小さなアプリ、link-picker を作った。その中身をざっくり紹介する。同じ話を、約 19 分の解説動画にもまとめた。

https://www.youtube.com/watch?v=-O8EYffUw20

:::message
2026-12-28 時点の link-picker v0.1.6 の話。Windows とブラウザの挙動は link-picker の文書と Microsoft・Google の公式ドキュメントに基づく。今後変わる可能性がある。
:::

## TL;DR

- 仮想デスクトップを使っていると、リンクを押したときに別のデスクトップへ飛ばされることがある。しかも、開くプロファイルは選べない
- link-picker を既定のブラウザにすると、リンクを押すたびに今のデスクトップに選択ウィンドウが出て、開くプロファイルとデスクトップを選べる
- 既定の開き先は「このデスクトップ」で、前回使ったプロファイルも選択済み。「開く」がカーソルの下に出るので、もう一度クリックするだけで開ける
- 開いたリンクはローカルのファイルにだけ記録して、`Ctrl+Alt+H` の履歴ウィンドウから別のプロファイルで開き直せる
- **使っているのは公式に公開されている Windows API だけ**。ブラウザのウィンドウは外から動かせないので、自分のウィンドウを移動させてデスクトップを切り替える

https://github.com/pollenjp/link-picker

## 作った理由

1 つ目は、リンクを押すと別のデスクトップへ飛んでしまうこと。たとえばデスクトップ 1 でブラウザを見てからデスクトップ 2 へ移り、チャットアプリ内のリンクを押す。すると、リンクはデスクトップ 1 のブラウザで開き、画面もデスクトップ 1 へ切り替わってしまう。作業していたのはデスクトップ 2 なのに。

![既定のブラウザだけだと、デスクトップ 2 で押したリンクがデスクトップ 1 で開き、画面も移る](/images/2026-12-27-link-picker/anim-jump.gif)

既定のブラウザは最後に使ったウィンドウで開くため、そのウィンドウが別のデスクトップにあると Windows が画面を切り替えてしまう。Microsoft のドキュメント (`IVirtualDesktopManager`) にも、アプリは利用者を勝手に別の仮想デスクトップへ切り替えるのを避けるべきだとあり、まさにこの場面が例に挙がっている。

2 つ目は、開くプロファイルを選べないこと。Chrome や Edge では、仕事用と個人用のようにプロファイルを分けられる。でもリンクは最後に使ったウィンドウで開くので、プロファイルもそのウィンドウ次第になる。

## link-picker でできること

![link-picker なら、押した場所に選択ウィンドウが出て、選んだプロファイルで今のデスクトップに開く](/images/2026-12-27-link-picker/anim-pick.gif)

- **別のデスクトップへ飛ばない**: 選択ウィンドウは今のデスクトップに出る。既定は「このデスクトップ」
- **プロファイルを選べる**: 左の列にプロファイルが並ぶ。前回使ったプロファイルが選択済みなので、同じならもう一度クリックするだけ
- **履歴と設定**: 開いたリンクの履歴から、別のプロファイルで開き直せる。設定は専用の設定ウィンドウと CLI コマンドから変更できる

link-picker は [GitHub で公開している](https://github.com/pollenjp/link-picker) ので、気になった人は使ってみてほしい (Windows 11 x64 向け)。ここからは細かい仕様と仕組みを見ていく。

## 選択ウィンドウ

![選択ウィンドウの再現。上に URL、左にプロファイル、右にデスクトップ、下にキー案内とボタン](/images/2026-12-27-link-picker/picker.png)

一番上は開こうとしている URL で、ドメインを太字にして行き先が一目で分かるようにした。左の列はプロファイルごとのカードで、画像 (無ければ頭文字) とブラウザのバッジが付く。プロファイルごとに並ぶのは Chrome・Edge・Brave・Vivaldi などの Chromium 系ブラウザで、Firefox などはブラウザごとに 1 行になる。

右の列はデスクトップ。「現在」のラベルが付いた今のデスクトップが先頭で、最初からこれが選ばれている。ほかのデスクトップを選ぶと、link-picker がそちらへ切り替えてから開く。

![右の列でデスクトップ 1 を選ぶと、切り替わってから開く](/images/2026-12-27-link-picker/anim-switch.gif)

操作はキーだけでも完結する。↑ ↓ で行、Tab か ← → で列、数字でその番号の行を選び、Enter で開く。開いている間は IME を無効にするので、日本語入力がオンでも数字キーがそのまま効く。

マウスだけなら、その場でもう一度クリックすれば開ける (「開く」がカーソルの下に来る位置に出す。画面端でスペースが足りなければ、カーソルをボタンの上へ動かす)。

リンクを押すたびに出るものなので、起動の速さを大事にした。Rust で書いた単一の exe で、画面は Win32 と Direct2D で直接描画している (WebView2 のようなフレームワークは、起動が遅くなるので使わなかった)。

## 履歴とトレイ

リンクを開くたびに、URL・日時・ブラウザとプロファイル・デスクトップの名前を `%APPDATA%\link-picker\history.json` に記録する (新しい順に 500 件まで)。記録先はローカルのファイルだけで、外部への通信はしない。

設定で「システムトレイに常駐する」をオンにすると、トレイアイコンか `Ctrl+Alt+H` で今のデスクトップに履歴ウィンドウを出せる。行を選んで Enter を押すと選択ウィンドウが出て、別のプロファイルやデスクトップで開き直せる。Shift+Enter なら元のプロファイルのまま今のデスクトップにすぐ開く。

常駐するのはトレイアイコンとショートカットを受け持つだけの軽いプロセスで、選択ウィンドウを出すのはリンクを押すたびに起動する別のプロセスにした。常駐をオフにしていても、リンクを選んで開く動きは変わらない。

設定 (選択ウィンドウに表示する行と並び順・表示位置・言語・履歴とトレイ) は専用の設定ウィンドウで変えられ、同じことを `link-picker --settings set …` のようなコマンドでも操作できる。

## 裏の仕組み

link-picker は公式に仕様が公開された Windows API だけを使うことにした。仮想デスクトップの公開 API (`IVirtualDesktopManager`) でできるのは、ウィンドウがどのデスクトップにあるか調べる・今のデスクトップにあるか調べる・指定のデスクトップへ移動させる、の 3 つだけ。デスクトップを切り替える操作は無く、動かせるのも自プロセスのウィンドウに限られる。

![今のデスクトップで開くシーケンス図](/images/2026-12-27-link-picker/open-seq.png)

「このデスクトップ」で開くときは、選んだブラウザのウィンドウを列挙し、AppUserModelID (タスクバーがウィンドウをまとめる ID) でプロファイルを見分ける。Chrome なら `Chrome.UserData.Profile1` のようにプロファイルごとに違うため、今のデスクトップにあるかが分かる。あれば前面に出してからブラウザを起動し (そこにタブが開く)、無ければ `--new-window` を付けて今のデスクトップに新しいウィンドウを開く。

![ほかのデスクトップへ移るシーケンス図](/images/2026-12-27-link-picker/switch-seq.png)

ほかのデスクトップへ移る方は、少し工夫が要った。透明にした自分のウィンドウをそのデスクトップへ移動させて、前面に出す。すると Windows は、前面に出たウィンドウがあるデスクトップへ画面を切り替える。1 つ目の困りごとを起こしていたのと同じ動きを、今度はユーザーが選んだときにだけ利用する形になる。1 秒待っても切り替わらなければ `Ctrl+Win+←` か `→` のキー入力を送り、それでも移れなければ開かずに通知する。

既定のブラウザに設定するのはユーザーで、link-picker がするのはブラウザとして登録し、Windows の「既定のアプリ」設定のページを開くところまでにした。

## インストールと限界

[release](https://github.com/pollenjp/link-picker/releases/latest) にインストーラー (MSI) と zip を置いている。どちらも管理者権限は不要で、今のユーザー環境にだけ入る。入れたらスタートメニューの「Link Picker」(設定ウィンドウ) から「既定のアプリの設定を開く」を押し、HTTP と HTTPS の既定を Link Picker にする。

限界もある。

- MSI にも exe にもコード署名を付けていない。個人で開発しているからで、コードの問題でも技術的な限界でもない。ただそのせいで、開くときに SmartScreen の警告が出ることがあり、Smart App Control が有効な PC では Windows に起動を止められることがある
- Windows 11 (x64) 向けで、Windows 10 では動作確認していない
- アプリが特定のブラウザを直接指定して開くリンク (Windows や一部アプリの Microsoft Edge 固定など) は、既定のブラウザを通らないため渡されない
- プロファイルを選べるのは、対応している Chromium 系ブラウザだけ。Firefox などは 1 行になり、URL だけを渡して起動する

## おわりに

作るときに大事にしたのは、今いるデスクトップから勝手に連れ出されないこと、開くプロファイルを自分で選べること。それと、リンクを押すたびに出るものなので、すぐ表示されてクリックか Enter だけで開けること。

仮想デスクトップとプロファイルを使い分けている人は、リンクを押したときにどこで開いているかを、一度見ておくとよいでしょう。

もし誤っているところがありましたらごめんなさい。コメントで教えてもらえると助かります。

## 参考

- [link-picker (GitHub)](https://github.com/pollenjp/link-picker)・[README (日本語)](https://github.com/pollenjp/link-picker/blob/main/README.ja.md)
- [link-picker の設計](https://github.com/pollenjp/link-picker/blob/main/docs/superpowers/specs/2026-12-13-link-picker-design.md)
- [IVirtualDesktopManager interface (Microsoft Learn)](https://learn.microsoft.com/en-us/windows/win32/api/shobjidl_core/nn-shobjidl_core-ivirtualdesktopmanager)
- [Virtual Desktop Switching in Windows 10 (Microsoft Learn)](https://learn.microsoft.com/en-us/archive/blogs/winsdk/virtual-desktop-switching-in-windows-10)
- [Virtual desktops are an end-user window management feature, not a programmatic one (The Old New Thing)](https://devblogs.microsoft.com/oldnewthing/20201123-00/?p=104476)
- [Launch the Default Apps settings page (Microsoft Learn)](https://learn.microsoft.com/en-us/windows/apps/develop/launch/launch-default-apps-settings)
- [Application User Model IDs (Microsoft Learn)](https://learn.microsoft.com/en-us/windows/win32/shell/appids)
