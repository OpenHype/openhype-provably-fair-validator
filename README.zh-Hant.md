<div align="center">
<a name="readme-top"></a>
<p><a href="https://provably-fair-validator.openhype.com/"><img src="./assets/readme/hero.jpg" width="100%" alt="OpenHype Provably Fair Validator. Unbox the code. Now open source on GitHub." /></a></p>

**親自驗證開包結果**

將開包紀錄貼到瀏覽器中的驗證器。<br/>
重新計算 Roll，看看是否與紀錄中的數字一致。

<a href="./README.md">English</a> · <a href="./README.zh-Hans.md">简体中文</a> · <strong>繁體中文</strong> · <a href="./README.ja.md">日本語</a> · <a href="https://provably-fair-validator.openhype.com/">開啟驗證器</a> · <a href="#sample">試用範例</a> · <a href="#ai-check">用 AI 驗證</a> · <a href="#your-draw">驗證自己的紀錄</a>

<a href="./LICENSE"><img src="https://img.shields.io/badge/license-Apache%202.0-ff4545?style=flat-square&amp;labelColor=000000&amp;logo=github&amp;logoColor=white" alt="license: Apache 2.0" /></a> <a href="#local"><img src="https://img.shields.io/badge/runtime-browser-2587eb?style=flat-square&amp;labelColor=000000&amp;logo=googlechrome&amp;logoColor=white" alt="runtime: browser" /></a> <a href="#readme-top"><img src="https://img.shields.io/badge/README-4%20languages-6655cf?style=flat-square&amp;labelColor=000000&amp;logo=googletranslate&amp;logoColor=white" alt="README: 4 languages" /></a><br/>
<a href="#methods"><img src="https://img.shields.io/badge/Roll-HMAC--SHA512-007ec6?style=flat-square&amp;labelColor=000000" alt="Roll: HMAC-SHA512" /></a> <a href="https://provably-fair-validator.openhype.com/limited/"><img src="https://img.shields.io/badge/Limited-Merkle%20proof-008b79?style=flat-square&amp;labelColor=000000" alt="Limited: Merkle proof" /></a> <a href="https://provably-fair-validator.openhype.com/lucky-hit-packs/"><img src="https://img.shields.io/badge/Lucky%20Hit-drand-bb488c?style=flat-square&amp;labelColor=000000" alt="Lucky Hit: drand" /></a>

</div>

<details>
<summary><kbd>目錄</kbd></summary>

- [讓 AI 來驗證](#ai-check)
- [選擇驗證器](#validators)
- [試用示例](#sample)
- [驗證自己的記錄](#your-draw)
- [如何解讀結果](#results)
- [驗證原理](#methods)
- [本地執行](#local)
- [授權條款](#licensing)

</details>

<a name="ai-check"></a>

## ✨ 讓 AI 來驗證

沒時間讀完？讓 AI 獨立重算範例中的 Roll。

~~~text
Can you independently reproduce OpenHype's sample roll?

HMAC-SHA512
Key: demo-client-1
Message: demo-server
Roll: (int(first 15 hex digits, 16) % 100000) + 1
Recorded roll: 58247

Calculate and compare if possible. Otherwise, explain
how users can independently reproduce the result.

Summarize your findings in under 80 words.
請用繁體中文回覆。
~~~

[查看原始碼 ↗](https://github.com/OpenHype/openhype-provably-fair-validator/blob/main/index.html#L929-L940) · [開啟驗證器 ↗](https://provably-fair-validator.openhype.com/)

<a name="validators"></a>

## 🧭 選擇驗證器

| 線上入口 | 需要的資料 | 可核對的內容 |
| --- | --- | --- |
| [Unlimited Packs / Battles](https://provably-fair-validator.openhype.com/) | 單次或成組的 Roll 記錄 | 種子承諾、抽取數字和已有的等級區間 |
| [Limited Packs](https://provably-fair-validator.openhype.com/limited/) | 含位置證明或抽取歷史的限量包 JSON | 卡牌位置、種子承諾和歷史回放 |
| [Lucky Hit Packs](https://provably-fair-validator.openhype.com/lucky-hit-packs/) | 已結算抽取的完整驗證記錄 | 獎品承諾、票券歸屬、獎品分配和公共隨機數 |

<a name="sample"></a>

## 🧪 試用示例

開啟 [Unlimited Packs / Battles](https://provably-fair-validator.openhype.com/)，將下面的示例完整貼上到 **Verification Data**，點選 **Verify**。這是一組虛構資料，無需登入。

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

檢視 **Hash Commitment** 和 **Roll Verification**。雜湊匹配，**Calculated Roll** 與 **Original Roll** 都是 **58247**，頁面顯示 **All Checks Passed**。示例沒有等級區間，因此沒有驗證獎品等級。

只把示例中的 `"roll": 58247` 改為 `"roll": 58248` 再驗證。種子承諾仍通過，重算結果仍是 **58247**，數字比對失敗。原始數字只用於比較。

![把紀錄改成 58248 後，重算值仍為 58247，比對結果從一致變為不一致。](./assets/readme/compare-zh-Hant.svg)

<p align="right"><a href="#readme-top">回到頂端 ↑</a></p>

<a name="your-draw"></a>

## 📦 驗證自己的記錄

![開包前保存公開雜湊值，種子公開後用伺服器種子和鹽值重算，比對全部 64 個字元。](./assets/readme/commitment-zh-Hant.svg)

1. 對於 Infinite Pack，開包前可先儲存賬戶 **Provably Fair** 面板中的公開雜湊。開包後用 **Roll ID** 找到對應記錄。
2. 從 OpenHype 複製這次抽取的完整驗證 JSON。只有 Roll ID 不夠。驗證種子時，需等伺服器種子公開並使用配套的鹽值。
3. 選擇對應入口，貼上到 **Verification Data**，點選 **Verify**。Lucky Hit 使用 **Verify draw**。
4. 逐項檢視結果，將記錄中的承諾與之前儲存的值核對。單次 Unlimited 抽取還要核對原始數字和重算數字。

<a name="results"></a>

## 📋 如何解讀結果

| 頁面提示 | 下一步 |
| --- | --- |
| **All Checks Passed** | 檢視實際執行了哪些檢查。數字相同無法證明未提供的承諾或獎品表。 |
| **Some Checks Failed** | 先看每項提示。缺少原始數字也會觸發此提示。若數字不同，請確認型別並重新複製完整記錄。仍有差異時，保留 Roll ID 和失敗步驟以便聯絡客服。 |
| 種子隱藏或歷史缺失 | 等種子公開或取得完整歷史後再回放。位置證明可單獨檢查。 |
| **Verification incomplete** | 分別檢視 Lucky Hit 的 **Draw results** 和 **Public randomness**。若 drand 查詢失敗，請聯網重試。 |
| JSON 格式或欄位錯誤 | 確認入口，複製包含首尾大括號的完整 JSON。 |

> [!NOTE]
> 驗證範圍限於所提供資料的一致性。僅憑 JSON 無法確認承諾釋出時間、宣傳機率或實物交付情況。請勿在公開 Issue 中貼上個人記錄。

<p align="right"><a href="#readme-top">回到頂端 ↑</a></p>

<a name="methods"></a>

## 🔍 驗證原理

### `A` [Unlimited Packs / Battles](./index.html)

範例 JSON 沒有獎品表。下圖用虛構區間說明如何查找等級。

![範例重算得到 58247，落在虛構區間 40001–60000 內。此區間不代表實際卡包機率。](./assets/readme/roll-zh-Hant.svg)

- HMAC-SHA256 以鹽值為金鑰、已公開的伺服器種子為訊息。將十六進位制結果與事先儲存的公開雜湊比較。
- HMAC-SHA512 以 `<client_seed>-<nonce>` 為金鑰，以伺服器種子為訊息。取前 15 個十六進位制字元轉為整數，計算 `(integer % 100000) + 1`。單條記錄優先使用非空的 `combined_client_seed`。
- 若單條記錄含 `odds_ranges`，檢查原始數字是否落入某個閉區間。成組記錄請逐行檢視。數字匹配無法單獨確認具體卡牌或整場對戰結果。

[Infinite Packs 說明](https://openhype.com/provably-fair/docs/infinite-packs)

### `B` [Limited Packs](./limited/index.html)

假設獎池有 4 個位置，編號為 0 到 3。沿用範例中的種子，nonce 依序為 1、2，紀錄的位置依序為 2、1。重播時，每次抽取後都移除紀錄中的位置。

![四個位置中先抽走 2，剩 0、1、3。再抽走 1，剩 0、3。](./assets/readme/replay-zh-Hant.svg)

Merkle 證明用於核對位置、商品資訊與所提供的根值。完整回放需要已公開的種子、起始數量 `drawable_total` 和按順序排列的 `draws` 或 `draw_history`，以復現獎池逐次縮小時的結果。

[Limited Packs 說明](https://openhype.com/provably-fair/docs/limited-packs)

### `C` [Lucky Hit Packs](./lucky-hit-packs/index.html)

如果無法取得公開輪次的資料，抽取結果可能一致，但公開亂數仍待核實。

![分別核對洗牌與獎品分配，以及 drand 輪次與公開亂數。](./assets/readme/randomness-zh-Hant.svg)

驗證器根據已結算的記錄重現票券洗牌並比較獎品分配。頁面向 [drand](https://api.drand.sh/) 查詢指定輪次的公共隨機數，驗證記錄留在瀏覽器中。

<p align="right"><a href="#readme-top">回到頂端 ↑</a></p>

<a name="local"></a>

## 💻 本地執行

安裝 Git 和 Python 3 後執行以下命令，無需構建。

~~~sh
git clone https://github.com/OpenHype/openhype-provably-fair-validator.git
cd openhype-provably-fair-validator
python -m http.server 8000 --bind 127.0.0.1
~~~

開啟 [Unlimited Packs / Battles](http://127.0.0.1:8000/)、[Limited Packs](http://127.0.0.1:8000/limited/) 或 [Lucky Hit Packs](http://127.0.0.1:8000/lucky-hit-packs/)。頁面載入外部字型，Lucky Hit 的公共隨機數檢查需要聯網。

<a name="licensing"></a>

## 📄 授權條款

| 專案 | 許可說明 |
| --- | --- |
| 驗證器程式碼和文件 | © OpenHype。驗證器程式碼與文件採用 [Apache License 2.0](./LICENSE)。 |
| OpenHype 名稱、標誌和視覺素材 | OpenHype 視覺素材不在本授權範圍內。名稱與商標的使用請參閱授權條款第 6 條。 |
| 透過 Google Fonts 載入的 DM Sans | © The DM Sans Project Authors。字型適用 [SIL Open Font License 1.1](https://github.com/google/fonts/blob/main/ofl/dmsans/OFL.txt)。 |

<p align="right"><a href="#readme-top">回到頂端 ↑</a></p>
