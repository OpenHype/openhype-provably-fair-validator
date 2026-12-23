<a href="https://provably-fair-validator.openhype.com/"><img src="./assets/readme/hero.jpg" width="100%" alt="OpenHype Provably Fair Validator. Unbox the code. Now open source on GitHub." /></a>

<p align="center">
  <a href="./README.md">English</a> &nbsp;·&nbsp; <a href="./README.zh-Hans.md">简体中文</a> &nbsp;·&nbsp; <a href="./README.zh-Hant.md">繁體中文</a> &nbsp;·&nbsp; <strong>日本語</strong>
</p>

<p align="center">
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-Apache--2.0-blue.svg" alt="License: Apache-2.0" /></a>
  <a href="https://provably-fair-validator.openhype.com/"><img src="https://img.shields.io/badge/Roll-HMAC--SHA512-0078FF.svg" alt="Roll: HMAC-SHA512" /></a>
  <a href="https://provably-fair-validator.openhype.com/limited/"><img src="https://img.shields.io/badge/Limited-Merkle%20proof-16a085.svg" alt="Limited: Merkle proof" /></a>
  <a href="https://provably-fair-validator.openhype.com/lucky-hit-packs/"><img src="https://img.shields.io/badge/Lucky%20Hit-drand-7652bd.svg" alt="Lucky Hit: drand" /></a>
</p>

**開封履歴の数字を自分で再現してみましょう。** ブラウザの検証ツールにデータを貼り付けると、記録されたロールと再計算した値を比較できます。

## AI に検証してもらう

全文を読む時間がないときは、以下のプロンプトをコピーして AI に検証を依頼できます。

~~~text
Verify OpenHype's Provably Fair Validator:
https://github.com/OpenHype/openhype-provably-fair-validator

Review the implementation and independently reproduce
the verification example provided in the README.

Answer these three questions:

1. Does the calculated result match the recorded result?
2. Can users independently verify their own draws?
3. How does the verification work, in simple terms?

Start with a clear verdict:
✅ Verified / ❌ Mismatch / ⚠️ Inconclusive

Keep your response under 500 words, ideally under 150.
Use plain language for non-technical users.
Base your conclusions on actual evidence.
If you cannot access or execute the code, say so.
日本語で回答してください。
~~~

## 検証ツールを選ぶ

| 検証ページ | 必要なデータ | 確認できる内容 |
| --- | --- | --- |
| [Unlimited Packs / Battles](https://provably-fair-validator.openhype.com/) | 単一または複数のロールの記録 | シードのコミットメント、ロール、提供された等級の範囲 |
| [Limited Packs](https://provably-fair-validator.openhype.com/limited/) | 位置の証明または抽選履歴を含む JSON | カードの位置、シードのコミットメント、抽選履歴の再現 |
| [Lucky Hit Packs](https://provably-fair-validator.openhype.com/lucky-hit-packs/) | 確定した抽選の検証用データ一式 | 賞品のコミットメント、チケットの所有者、賞品の割り当て、公開乱数 |

## サンプルを試す

[Unlimited Packs / Battles](https://provably-fair-validator.openhype.com/) を開き、以下の JSON 全体を **Verification Data** に貼り付けて **Verify** を押します。架空のデータなので、ログインは不要です。

~~~json
{
  "server_seed": "demo-server",
  "secret_salt": "demo-salt",
  "public_hash": "6d22a9ec784b0ca52915e0135208268a277c5cf49b13e04fe294221544562a15",
  "client_seed": "demo-client",
  "nonce": 1,
  "roll": 58247
}
~~~

**Hash Commitment** と **Roll Verification** を確認してください。ハッシュが一致し、**Calculated Roll** と **Original Roll** はともに **58247** です。**All Checks Passed** と表示されます。この例には等級の範囲が含まれていないため、賞品の等級は検証されません。

次に、サンプルの `"roll": 58247` だけを `"roll": 58248` に変更してください。コミットメントは引き続き一致しますが、再計算の結果は **58247** のままなのでロールの照合に失敗します。記録された値は比較にのみ使われます。

![記録値を 58248 に変えても再計算の結果は 58247 のままで、照合は不一致になります。](./assets/readme/compare-ja.svg)

## 自分の抽選を検証する

![開封前に公開ハッシュを保存し、公開後のサーバーシードとソルトで再計算して 64 文字を照合します。](./assets/readme/commitment-ja.svg)

1. Infinite Pack の場合、開封前にアカウントの **Provably Fair** パネルで公開ハッシュを保存しておくと、後から照合できます。開封後は **Roll ID** で該当する履歴を探します。
2. OpenHype からその抽選の検証用 JSON 全体をコピーします。Roll ID だけでは検証できません。シードの検証には、公開されたサーバーシードと対になるソルトが必要です。
3. 対応するページの **Verification Data** に貼り付け、**Verify** を押します。Lucky Hit では **Verify draw** を押します。
4. 各項目を読み、コミットメントを保存済みの値と照合します。Unlimited の単一ロールでは、元の値と再計算した値を開封履歴と照らし合わせます。

## 結果の読み方

| 表示 | 確認すること |
| --- | --- |
| **All Checks Passed** | 実行された項目を確認します。ロールの一致だけでは、入力に含まれないコミットメントや賞品表は確認できません。 |
| **Some Checks Failed** | 元のロールが欠けていても表示されます。値が異なる場合は種類を確認し、データ全体を再度コピーしてください。解決しない場合は Roll ID と該当項目を控えてサポートへ連絡してください。 |
| シードが未公開、または履歴が不足 | 公開後に再試行するか、履歴全体を取得します。位置の証明は単独で検証できます。 |
| **Verification incomplete** | Lucky Hit の **Draw results** と **Public randomness** を別々に確認します。drand に接続できない場合は通信環境を確認して再試行してください。 |
| JSON の形式や項目にエラーがある | ページの種類を確認し、両端の波括弧を含めてコピーします。 |

検証の対象は入力データの整合性です。JSON だけでは、コミットメントの公開時刻、告知された確率、現物の配送は確認できません。個人の抽選記録を公開 Issue に投稿しないでください。

## 検証の仕組み

### [Unlimited Packs / Battles](./index.html)

サンプルに賞品表は含まれません。図の等級範囲は説明用の架空の例です。

![再計算した 58247 は架空の範囲 40001～60000 に入ります。実際のパックの確率とは無関係です。](./assets/readme/roll-ja.svg)

- ソルトを鍵、公開されたサーバーシードをメッセージとして HMAC-SHA256 を計算し、16 進数の結果を保存済みの公開ハッシュと比較します。
- HMAC-SHA512 では鍵に `<client_seed>-<nonce>`、メッセージにサーバーシードを使います。先頭の 16 進数 15 桁を整数に変換し、`(integer % 100000) + 1` を計算します。単一の記録では空でない `combined_client_seed` が優先されます。
- 単一の記録に `odds_ranges` がある場合は、元のロールが上下限を含む範囲に入るか確認します。複数の場合は表の各行を確認します。ロールだけではカードの特定やバトル全体の検証はできません。

[Infinite Packs ガイド](https://openhype.com/provably-fair/docs/infinite-packs)

### [Limited Packs](./limited/index.html)

位置番号が 0～3 の 4 枚で、サンプルと同じシードを使う例です。nonce が 1、2 のとき、記録された位置は順に 2、1 です。再現時には次の抽選の前に、記録された位置を取り除きます。

![元の位置 2 が選ばれると 0、1、3 が残り、次に 1 が選ばれると 0、3 が残ります。](./assets/readme/replay-ja.svg)

マークル証明で位置と商品情報を入力されたルートと照合します。抽選ごとに残数が減る過程を再現するには、公開済みのシード、初期数 `drawable_total`、順序どおりの履歴 `draws` または `draw_history` が必要です。

[Limited Packs ガイド](https://openhype.com/provably-fair/docs/limited-packs)

### [Lucky Hit Packs](./lucky-hit-packs/index.html)

公開ラウンドのデータを取得できない場合、抽選結果が一致しても公開乱数の確認は未完了のままです。

![チケットの順序と賞品の割り当て、drand ラウンドと公開乱数を別々に確認します。](./assets/readme/randomness-ja.svg)

確定した記録からチケットのシャッフルを再現し、賞品の割り当てを照合します。[drand](https://api.drand.sh/) から指定ラウンドの公開乱数を取得します。検証用の記録はブラウザ内に保持されます。

## ローカルで実行する

Git と Python 3 をインストールし、以下を実行します。ビルドは不要です。

~~~sh
git clone https://github.com/OpenHype/openhype-provably-fair-validator.git
cd openhype-provably-fair-validator
python -m http.server 8000 --bind 127.0.0.1
~~~

[Unlimited Packs / Battles](http://127.0.0.1:8000/)、[Limited Packs](http://127.0.0.1:8000/limited/)、[Lucky Hit Packs](http://127.0.0.1:8000/lucky-hit-packs/) を開きます。各ページは外部フォントを読み込みます。Lucky Hit の公開乱数の照合にはインターネット接続が必要です。

## License

| 対象 | ライセンス情報 |
| --- | --- |
| 検証コードとドキュメント | © OpenHype。検証コードとドキュメントには [Apache License 2.0](./LICENSE) が適用されます。 |
| OpenHype の名称、ロゴ、画像 | OpenHype の画像はライセンスの対象外です。名称・商標の使用については第 6 条をご覧ください。 |
| Google Fonts から読み込む DM Sans | © The DM Sans Project Authors。フォントには [SIL Open Font License 1.1](https://github.com/google/fonts/blob/main/ofl/dmsans/OFL.txt) が適用されます。 |
