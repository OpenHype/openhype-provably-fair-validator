<a href="https://provably-fair-validator.openhype.com/"><img src="./assets/readme/hero.jpg" width="100%" alt="OpenHype Provably Fair Validator. Unbox the code. Now open source on GitHub." /></a>

<p align="center">
  <strong>English</strong> &nbsp;·&nbsp; <a href="./README.zh-Hans.md">简体中文</a> &nbsp;·&nbsp; <a href="./README.zh-Hant.md">繁體中文</a> &nbsp;·&nbsp; <a href="./README.ja.md">日本語</a>
</p>

<p align="center">
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-Apache--2.0-blue.svg" alt="License: Apache-2.0" /></a>
  <a href="https://provably-fair-validator.openhype.com/"><img src="https://img.shields.io/badge/Roll-HMAC--SHA512-0078FF.svg" alt="Roll: HMAC-SHA512" /></a>
  <a href="https://provably-fair-validator.openhype.com/limited/"><img src="https://img.shields.io/badge/Limited-Merkle%20proof-16a085.svg" alt="Limited: Merkle proof" /></a>
  <a href="https://provably-fair-validator.openhype.com/lucky-hit-packs/"><img src="https://img.shields.io/badge/Lucky%20Hit-drand-7652bd.svg" alt="Lucky Hit: drand" /></a>
</p>

**Can you reproduce the roll from your pack opening?** Paste a draw record into the browser validator to compare the recorded result with a fresh calculation.

[Try a sample](#try-a-sample) · [Check your own draw](#check-your-own-draw) · [Understand the result](#understand-the-result) · [Run locally](#run-locally)

## Let AI Verify It

Too long to read? Copy the prompt below and let AI do the checking.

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
Reply in English.
~~~

## Choose a validator

| Open in your browser | What to paste | What you can check |
| --- | --- | --- |
| [Unlimited Packs / Battles](https://provably-fair-validator.openhype.com/) | A single roll or a compatible roll bundle | Seed commitment, recorded rolls and available tier ranges |
| [Limited Packs](https://provably-fair-validator.openhype.com/limited/) | Limited pack JSON with position proof or draw history | Card position against the supplied Merkle root, seed commitment and draw replay when data is available |
| [Lucky Hit Packs](https://provably-fair-validator.openhype.com/lucky-hit-packs/) | A settled draw's fairness transcript | Prize commitments, ticket ownership, awards and public randomness |

## Try a sample

Open [Unlimited Packs / Battles](https://provably-fair-validator.openhype.com/), paste this entire example into **Verification Data**, then select **Verify**. These fictional values work without an OpenHype account.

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

Look for **Hash Commitment** and **Roll Verification**. The hash matches, and **Calculated Roll** and **Original Roll** both read **58247**. You should see **All Checks Passed**. This sample contains no tier ranges, so it checks no prize tier.

**Try one change.** In the sample, change only `"roll": 58247` to `"roll": 58248` and verify again. The commitment still passes. The calculated roll stays at **58247**, so the roll comparison fails. The recorded number is what you compare against, never an input to the calculation.

![Editing the recorded roll to 58248 leaves the calculated roll at 58247. Only the comparison changes.](./assets/readme/compare-en.svg)

## Check your own draw

![Before opening, save the public hash. After reveal, use the server seed and salt to recompute it and compare all 64 characters.](./assets/readme/commitment-en.svg)

1. Find the opening you want to check. For an Infinite Pack, use its **Roll ID** and the **Provably Fair** panel in your account. Save the public hash before opening if you want to compare it independently later.
2. Copy the complete verification JSON for that draw from OpenHype. A Roll ID alone is insufficient. For seed-based checks, wait until the server seed is revealed and use the salt for that seed.
3. [Choose the matching validator](#choose-a-validator). Paste the JSON into **Verification Data** and select **Verify** or **Verify draw** for Lucky Hit.
4. Read each check. Compare the supplied commitment with the one you saved before the draw. For a single Unlimited roll, compare both numbers with the record for your Roll ID.

## Understand the result

| What you see | What to do |
| --- | --- |
| **All Checks Passed** | Check which steps ran. A matching roll alone says nothing about a missing commitment or prize table. |
| **Some Checks Failed** | Read the individual messages. A missing original roll can trigger this banner. If two values disagree, copy the full record again and check the draw and pack type. Keep the Roll ID and the failed step for support if the mismatch persists. |
| Hidden seed or missing history | Retry after reveal or obtain the complete history for Limited replay. A position proof can be checked separately. |
| **Verification incomplete** on Lucky Hit | Inspect **Draw results** and **Public randomness** separately. If the drand lookup was unavailable, retry with a network connection. |
| Invalid JSON or unrecognized fields | Use the correct page and paste the complete JSON object, including both outer braces. |

These checks establish consistency with the inputs provided. The JSON alone cannot establish when a commitment was published, whether the supplied odds were advertised, or whether a physical prize was delivered. Keep personal draw records out of public issues.

## How the checks work

### [Unlimited Packs / Battles](./index.html)

The sample has no prize table. The scale below uses fictional ranges to show how a tier lookup works.

![The demo produces roll 58247. A fictional inclusive interval of 40001–60000 contains it. These are not pack odds.](./assets/readme/roll-en.svg)

- **Commitment** — HMAC-SHA256 uses the secret salt as key and the revealed server seed as message. Compare the hex output with the saved public hash.
- **Roll** — HMAC-SHA512 uses `<client_seed>-<nonce>` as key and the server seed as message. Interpret the first 15 hex digits as an integer. The roll is `(integer % 100000) + 1`. A single record uses `combined_client_seed` when present and nonempty.
- **Range** — For a single recorded roll with `odds_ranges`, the validator looks for an inclusive range containing that number. For bundles, inspect each roll in the table. A roll match does not independently verify card identity or the entire battle outcome.

[Infinite Packs guide](https://openhype.com/provably-fair/docs/infinite-packs)

### [Limited Packs](./limited/index.html)

For example, start with four positions numbered 0–3 and reuse the sample seeds. With nonces 1 and 2, the recorded positions are 2 and 1. Replay removes each recorded position before the next draw.

![With four starting positions, drawing 2 leaves 0, 1 and 3. Drawing 1 next leaves 0 and 3.](./assets/readme/replay-en.svg)

A Merkle proof checks the supplied position and product details against the supplied root. Full replay uses the revealed seed, starting pool size (`drawable_total`) and ordered history (`draws` or `draw_history`) to reproduce draws as the pool shrinks.

[Limited Packs guide](https://openhype.com/provably-fair/docs/limited-packs)

### [Lucky Hit Packs](./lucky-hit-packs/index.html)

If the public round cannot be retrieved, the draw may still match while the randomness check remains incomplete.

![Check the ticket shuffle and awards separately from the drand round and public randomness.](./assets/readme/randomness-en.svg)

The validator checks the settled transcript, reproduces the ticket shuffle and compares awards. It requests the selected public round from [drand](https://api.drand.sh/) to check the randomness. The transcript stays in your browser.

## Run locally

With Git and Python 3 installed, run the following commands. No build step is required.

~~~sh
git clone https://github.com/OpenHype/openhype-provably-fair-validator.git
cd openhype-provably-fair-validator
python -m http.server 8000 --bind 127.0.0.1
~~~

Open [Unlimited Packs / Battles](http://127.0.0.1:8000/), [Limited Packs](http://127.0.0.1:8000/limited/) or [Lucky Hit Packs](http://127.0.0.1:8000/lucky-hit-packs/). The pages load external fonts. Lucky Hit also needs network access for the public round check.

## License

| Component | License or notice |
| --- | --- |
| Validator code and documentation | © OpenHype. Licensed under the [Apache License 2.0](./LICENSE). |
| OpenHype name, logo and artwork | OpenHype artwork is excluded from this license. Use of the OpenHype name and marks is subject to Section 6. |
| DM Sans, loaded via Google Fonts | © The DM Sans Project Authors. [SIL Open Font License 1.1](https://github.com/google/fonts/blob/main/ofl/dmsans/OFL.txt) applies to the font. |
