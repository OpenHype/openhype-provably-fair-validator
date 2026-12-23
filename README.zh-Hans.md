<div align="center">
<a name="readme-top"></a>
<p><a href="https://provably-fair-validator.openhype.com/"><img src="./assets/readme/hero.jpg" width="100%" alt="OpenHype Provably Fair Validator. Unbox the code. Now open source on GitHub." /></a></p>

**亲自验证开包结果**

将开包记录粘贴到浏览器中的验证器。<br/>
重新计算 Roll，看看它与记录中的数字是否一致。

<a href="./README.md">English</a> · <strong>简体中文</strong> · <a href="./README.zh-Hant.md">繁體中文</a> · <a href="./README.ja.md">日本語</a> · <a href="https://provably-fair-validator.openhype.com/">打开验证器</a> · <a href="#sample">试用示例</a> · <a href="#ai-check">用 AI 验证</a> · <a href="#your-draw">验证自己的记录</a>

<a href="./LICENSE"><img src="https://img.shields.io/badge/license-Apache%202.0-ff4545?style=flat-square&amp;labelColor=000000&amp;logo=github&amp;logoColor=white" alt="license: Apache 2.0" /></a> <a href="#local"><img src="https://img.shields.io/badge/runtime-browser-2587eb?style=flat-square&amp;labelColor=000000&amp;logo=googlechrome&amp;logoColor=white" alt="runtime: browser" /></a> <a href="#readme-top"><img src="https://img.shields.io/badge/README-4%20languages-6655cf?style=flat-square&amp;labelColor=000000&amp;logo=googletranslate&amp;logoColor=white" alt="README: 4 languages" /></a><br/>
<a href="#methods"><img src="https://img.shields.io/badge/Roll-HMAC--SHA512-007ec6?style=flat-square&amp;labelColor=000000" alt="Roll: HMAC-SHA512" /></a> <a href="https://provably-fair-validator.openhype.com/limited/"><img src="https://img.shields.io/badge/Limited-Merkle%20proof-008b79?style=flat-square&amp;labelColor=000000" alt="Limited: Merkle proof" /></a> <a href="https://provably-fair-validator.openhype.com/lucky-hit-packs/"><img src="https://img.shields.io/badge/Lucky%20Hit-drand-bb488c?style=flat-square&amp;labelColor=000000" alt="Lucky Hit: drand" /></a>

</div>

<details>
<summary><kbd>目录</kbd></summary>

- [让 AI 来验证](#ai-check)
- [选择验证器](#validators)
- [试用示例](#sample)
- [验证自己的记录](#your-draw)
- [如何解读结果](#results)
- [验证原理](#methods)
- [本地运行](#local)
- [许可证](#licensing)

</details>

<a name="ai-check"></a>

## ✨ 让 AI 来验证

没时间读完？让 AI 独立复算示例中的 Roll。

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
请用简体中文回复。
~~~

[查看源代码 ↗](https://github.com/OpenHype/openhype-provably-fair-validator/blob/main/index.html#L929-L940) · [打开验证器 ↗](https://provably-fair-validator.openhype.com/)

<a name="validators"></a>

## 🧭 选择验证器

| 在线入口 | 需要的数据 | 可核对的内容 |
| --- | --- | --- |
| [Unlimited Packs / Battles](https://provably-fair-validator.openhype.com/) | 单次或成组的 Roll 记录 | 种子承诺、抽取数字和已有的等级区间 |
| [Limited Packs](https://provably-fair-validator.openhype.com/limited/) | 含位置证明或抽取历史的限量包 JSON | 卡牌位置、种子承诺和历史回放 |
| [Lucky Hit Packs](https://provably-fair-validator.openhype.com/lucky-hit-packs/) | 已结算抽取的完整验证记录 | 奖品承诺、票券归属、奖品分配和公共随机数 |

<a name="sample"></a>

## 🧪 试用示例

打开 [Unlimited Packs / Battles](https://provably-fair-validator.openhype.com/)，将下面的示例完整粘贴到 **Verification Data**，点击 **Verify**。这是一组虚构数据，无需登录。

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

查看 **Hash Commitment** 和 **Roll Verification**。哈希匹配，**Calculated Roll** 与 **Original Roll** 都是 **58247**，页面显示 **All Checks Passed**。示例没有等级区间，因此没有验证奖品等级。

只把示例中的 `"roll": 58247` 改为 `"roll": 58248` 再验证。种子承诺仍通过，重算结果仍是 **58247**，数字比对失败。原始数字只用于比较。

![把记录改成 58248 后，重算值仍为 58247，比对结果从一致变为不一致。](./assets/readme/compare-zh-Hans.svg)

<p align="right"><a href="#readme-top">返回顶部 ↑</a></p>

<a name="your-draw"></a>

## 📦 验证自己的记录

![开包前保存公开哈希，种子公开后用服务器种子和盐值重算，比较全部 64 个字符。](./assets/readme/commitment-zh-Hans.svg)

1. 对于 Infinite Pack，开包前可先保存账户 **Provably Fair** 面板中的公开哈希。开包后用 **Roll ID** 找到对应记录。
2. 从 OpenHype 复制这次抽取的完整验证 JSON。只有 Roll ID 不够。验证种子时，需等服务器种子公开并使用配套的盐值。
3. 选择对应入口，粘贴到 **Verification Data**，点击 **Verify**。Lucky Hit 使用 **Verify draw**。
4. 逐项查看结果，将记录中的承诺与之前保存的值核对。单次 Unlimited 抽取还要核对原始数字和重算数字。

<a name="results"></a>

## 📋 如何解读结果

| 页面提示 | 下一步 |
| --- | --- |
| **All Checks Passed** | 查看实际执行了哪些检查。数字相同无法证明未提供的承诺或奖品表。 |
| **Some Checks Failed** | 先看每项提示。缺少原始数字也会触发此提示。若数字不同，请确认类型并重新复制完整记录。仍有差异时，保留 Roll ID 和失败步骤以便联系客服。 |
| 种子隐藏或历史缺失 | 等种子公开或取得完整历史后再回放。位置证明可单独检查。 |
| **Verification incomplete** | 分别查看 Lucky Hit 的 **Draw results** 和 **Public randomness**。若 drand 查询失败，请联网重试。 |
| JSON 格式或字段错误 | 确认入口，复制包含首尾大括号的完整 JSON。 |

> [!NOTE]
> 验证范围限于所提供数据的一致性。仅凭 JSON 无法确认承诺发布时间、宣传概率或实物交付情况。请勿在公开 Issue 中粘贴个人记录。

<p align="right"><a href="#readme-top">返回顶部 ↑</a></p>

<a name="methods"></a>

## 🔍 验证原理

### `A` [Unlimited Packs / Battles](./index.html)

示例 JSON 没有奖品表。下图用虚构区间说明如何查找等级。

![示例重算得到 58247，落在虚构区间 40001–60000 内。该区间不代表实际卡包概率。](./assets/readme/roll-zh-Hans.svg)

- HMAC-SHA256 以盐值为密钥、已公开的服务器种子为消息。将十六进制结果与事先保存的公开哈希比较。
- HMAC-SHA512 以 `<client_seed>-<nonce>` 为密钥，以服务器种子为消息。取前 15 个十六进制字符转为整数，计算 `(integer % 100000) + 1`。单条记录优先使用非空的 `combined_client_seed`。
- 若单条记录含 `odds_ranges`，检查原始数字是否落入某个闭区间。成组记录请逐行查看。数字匹配无法单独确认具体卡牌或整场对战结果。

[Infinite Packs 说明](https://openhype.com/provably-fair/docs/infinite-packs)

### `B` [Limited Packs](./limited/index.html)

假设奖池有 4 个位置，编号为 0 到 3。沿用示例中的种子，nonce 依次为 1、2，记录的位置依次为 2、1。回放时，每次抽取后都移除记录中的位置。

![四个位置中先抽走 2，剩 0、1、3。再抽走 1，剩 0、3。](./assets/readme/replay-zh-Hans.svg)

Merkle 证明用于核对位置、商品信息与所提供的根值。完整回放需要已公开的种子、起始数量 `drawable_total` 和按顺序排列的 `draws` 或 `draw_history`，以复现奖池逐次缩小时的结果。

[Limited Packs 说明](https://openhype.com/provably-fair/docs/limited-packs)

### `C` [Lucky Hit Packs](./lucky-hit-packs/index.html)

如果无法获取公开轮次的数据，抽取结果可能一致，但公共随机数仍待核实。

![分别核对洗牌与奖品分配，以及 drand 轮次与公共随机数。](./assets/readme/randomness-zh-Hans.svg)

验证器根据已结算的记录重现票券洗牌并比较奖品分配。页面向 [drand](https://api.drand.sh/) 查询指定轮次的公共随机数，验证记录留在浏览器中。

<p align="right"><a href="#readme-top">返回顶部 ↑</a></p>

<a name="local"></a>

## 💻 本地运行

安装 Git 和 Python 3 后运行以下命令，无需构建。

~~~sh
git clone https://github.com/OpenHype/openhype-provably-fair-validator.git
cd openhype-provably-fair-validator
python -m http.server 8000 --bind 127.0.0.1
~~~

打开 [Unlimited Packs / Battles](http://127.0.0.1:8000/)、[Limited Packs](http://127.0.0.1:8000/limited/) 或 [Lucky Hit Packs](http://127.0.0.1:8000/lucky-hit-packs/)。页面加载外部字体，Lucky Hit 的公共随机数检查需要联网。

<a name="licensing"></a>

## 📄 许可证

| 项目 | 许可说明 |
| --- | --- |
| 验证器代码和文档 | © OpenHype。验证器代码和文档采用 [Apache License 2.0](./LICENSE)。 |
| OpenHype 名称、标志和视觉素材 | OpenHype 视觉素材不在本许可范围内。名称和商标的使用请参阅许可证第 6 条。 |
| 通过 Google Fonts 加载的 DM Sans | © The DM Sans Project Authors。字体适用 [SIL Open Font License 1.1](https://github.com/google/fonts/blob/main/ofl/dmsans/OFL.txt)。 |

<p align="right"><a href="#readme-top">返回顶部 ↑</a></p>
