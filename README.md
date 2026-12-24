# SlipOffset

[配布ZIPをダウンロード](./SlipOffset-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**時計がずれた引継ぎ票を照合する / Review handoff slips stamped by different clocks.**

印刷所で、印刷→製本と梱包→印刷の受渡しに、どちらも帳面上は5分かかった。時計に数分のずれがあれば、それぞれを「4分以内」と説明できる。では、**同じ時計補正のもとで両方とも4分以内だったと言えるか？** 最初の記入例の答えは「いいえ」。SlipOffset はこの違いを、設定例・該当行・計算式で示す。

## 日本語：使い始める

1. ZIPを展開し、同じフォルダー内の `index.html` をブラウザーで開く。サーバーや登録は不要。
2. 最初の台帳は照合済み。「端の値」で各票の最短・最長を実現する窓口別の補正を切り替える。「全件」の欄は、すべての目標を**同時に**満たすかを示す。
3. 台帳を編集したら「照合する」を押す。「入力と照合結果をJSON保存」で手元に残せる。保存したJSONには入力全文を含むので、共有前に確認する。再読み込みや記入例の読込みで編集中の内容は失われる。

```text
desk Press 0 0
desk Bind -3 3
desk Pack -3 3
check Bench Press 80 Bind 83 1 5
check Bridge Bind 100 Pack 101 1 1
ask Out Press 100 Bind 105 4
ask Back Pack 110 Press 115 4
```

- `desk 窓口 補正の下限 上限`：表示時刻に足す整数分。基準時計が正確だと分かっている場合は `0 0`。全窓口を先に宣言する。
- `check 票名 出発窓口 表示分 到着窓口 表示分 所要時間の下限 上限`：独立の観測などで分かっている実時間の範囲。目標値を根拠として混ぜない。
- `ask 票名 出発窓口 表示分 到着窓口 表示分 目標上限`：0分以上かつ上限以下かを問う。目標にちょうど一致しても合格。すべての check の後に置く。

上の例で `Bridge` は、表示差も既知の実時間も1分。したがって製本と梱包の時計補正は同じ値になる。往路を4分以内にするにはその値が−1分以下、復路では＋1分以上でなければならない。片方ずつなら正しい設定があるが、両立しない。どの記録が誤りかまでは判定できない。

同じ短い期間中、各窓口の補正が一定の整数分だったと仮定する。日付をまたぐ場合も同じ起点からの通算分を入力し、HHMM形式を使わない。時計の設定変更・ドリフト・日付誤り・押印の遅れは自動補正しない。結果は仮定に基づく可能性で、実測値や達成確率ではない。

## English: quick start

Extract the archive and open **index.html**, then click **English**. Pick an example or type your own ledger. File mode needs no network, web server or account. Click **Review slips** after editing; **Save ledger and report as JSON** saves both the original input and the result. Loading another example or reloading the page discards edits.

For each desk, a single correction in whole minutes applies to *all* stamps in the study period. Corrected elapsed time equals the raw difference plus the destination correction minus the origin correction. Use one common minute axis even across midnight, rather than HHMM numbers. Negative possible durations are reported, not clamped. Correction bounds and calibration durations must come from independently defensible observations.

- `desk NAME MIN MAX` declares an inclusive interval for that desk's correction.
- `check ID FROM START TO END MIN MAX` constrains the actual elapsed minutes for one calibration observation.
- `ask ID FROM START TO END CAP` asks whether an elapsed time in [0, CAP] is possible or guaranteed. Put all desks first, then checks, then asks. Blank lines and full-line comments beginning with # are ignored.

**Read the sample:** Out and Back each have a raw duration of 5 min and an attainable interval of 3–7 min. Their 4-minute promises can each hold in isolation. Out attains 3 with the Bind and Pack clocks both corrected by −2; Back attains 3 with both corrected by +2. The same pair cannot do both: the two durations add to 10 and the caps add to 8. If the calibration observations themselves conflict, SlipOffset suppresses all target verdicts and shows a conflicting chain of source rows instead.

**Verdicts:** Always = every calibration-consistent setting meets the target; Sometimes = at least one meets it and at least one misses; Never = none meet it. Endpoint witnesses can differ per row. The joint test independently answers whether there exists a *single* setting meeting all asks. For a conflicting cycle, the source constraints add to an impossibility (e.g. 0 ≤ −2); the identified cycle need not be shortest or unique.

## Input limits / 上限

1–24 desks, 0–100 checks, 1–32 asks. Desk corrections: −720…720 minutes; stamps: 0…100000; known durations and targets: 0…20000 (inclusive). Use whitespace-separated fields, canonical decimal integers without leading zeros, and 1–32 character labels containing Unicode letters, numbers or `_.-`. Names are case-sensitive; commands are case-insensitive. Desk names must be unique; checks and asks share a separate unique-ID namespace. Limit: 52,000 JavaScript string units and, for the CLI, 200,000 input bytes before decoding UTF-8.

## Command line / CLI

No install or package download; tested with Node.js 24. Run from the extracted folder:

```sh
node cli.cjs examples/two-promises.txt
node cli.cjs --json examples/backwards.txt
node cli.cjs --json - < examples/conflict.txt
```

The CLI accepts UTF-8 files or stdin. Exit 0: calibration constraints are consistent, even if no joint setting meets all targets. Inspect `result.joint.possible` for the joint verdict. Exit 1: calibration constraints conflict. Exit 2: invalid input or usage. JSON includes the ledger; browser exports also record the displayed endpoint, if any.

Method, comparisons and verification / 手法・比較・検証（配布ZIP内: `docs/verification.md`） · [MIT License](LICENSE)
