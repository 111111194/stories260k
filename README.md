# stories260k

[打开演示](https://111111194.github.io/stories260k/) · [查看 BSC 主网清单](https://bscscan.com/tx/0xa1365dcd81edeb61f1a120340a2aa17e4991528d5c4a2b0ac4d5f9e8c8c7ff35) · [阅读完整网页源码](index.html)

## 如果有一天，下载开源模型也要先做 KYC？

2026 年 12 月 9 日，美国两名众议员提出 TRACE Act，在提案说明中点名了 Hugging Face 和 GitHub。按草案，用户下载特定模型前，平台须收集并保存姓名、所在国家、所属机构等信息，还要验证邮箱和手机号。

截至 2026 年 12 月 14 日，这项类似 KYC（身份核验）的要求仍处于提案阶段。它只涉及符合草案条件的模型，Hugging Face 并未因此对所有开源模型实行下载实名制。

草案对基础模型的界定同时考虑来源及参数规模、指定情况或用途等条件。可参阅[提案人公告](https://gottheimer.house.gov/posts/release-gottheimer-moolenaar-introduce-bipartisan-legislation-to-stop-cybercriminals-from-using-open-source-ai-hacking-tools)及[草案原文，第 2、8、9 页](https://d12t4t5x3vyizu.cloudfront.net/gottheimer.house.gov/uploads/2026/12/TRACE_Act_xml.pdf)。

一份模型可以按开放许可分享，但如果下载入口变了，谁还能拿到同一份文件？我们选了一个会写故事的小模型，试着给它多留一条可独立验证的分发路径。

## 一笔交易能找回整个模型吗？

我们用一个能写英文故事的小模型做了实验。把压缩包拆成 23 份，分别写进 BNB Smart Chain 的交易输入。第 24 笔交易保存一张清单，记录每份数据的位置和整个文件的指纹。浏览器从清单出发，找回原文件，在本机完成推理。

## 亲手验证

1. 打开演示，点「从主网取回模型」。网页本身没有内置模型权重，不用连接钱包。
2. 看着 23 个格子依次亮起。点任意一个，就能在区块浏览器里查看对应交易。
3. 等页面显示「主网已核验」，输入 `Once upon a time`，点击「续写」。这时可以断网再试，或下载 ZIP 自行核对。

也可以把 `index.html` 下载到本地，用新版 Chrome 打开。推理和音效都在浏览器中完成，无需安装依赖。公共 RPC 节点能看到访问者的 IP 地址和查询记录，英文提示词留在本机。

## 一张清单如何找回整个文件

```text
清单交易哈希
    ↓ 读取交易输入，解析 EMI1M 清单
23 个有序的交易哈希
    ↓ 逐笔核对成功回执、区块、收件地址、金额和分片编号
1,102,635 字节的 ZIP
    ↓ 比对 SHA-256
模型权重 + 分词器 → 浏览器本地生成英文故事
```

| 项目 | 可复核的值 |
| --- | --- |
| 网络 | BNB Smart Chain 主网，Chain ID 56 |
| 清单交易 | `0xa1365dcd81edeb61f1a120340a2aa17e4991528d5c4a2b0ac4d5f9e8c8c7ff35` |
| ZIP 的 SHA-256 | `b94ef23e390d49edf4b0601fdcf12d4a46b7f66809e781a4ebd4ccf823f0b133` |
| 分片 | 前 22 份各 48,000 字节，最后一份 46,635 字节 |
| 本次发布成本 | 24 笔交易合计 0.002223861 BNB，按当次回执统计 |

数据交易的输入以 ASCII `EMI1C` 开头，接着是 4 字节大端序编号（从 0 起）和原始字节。清单以 `EMI1M` 开头，后面是 UTF-8 JSON，包含版本、链号、总长度、分片大小、SHA-256 和有序交易哈希。想自己实现读取器，可以从源码中的 `attempt`、`loadZip` 和 `build` 三个函数读起。

## 这次实验的边界

这是一种保存和分发小模型的思路。取回需要知道网络和格式，也需要能提供交易历史的节点。文件指纹能验证内容是否一致，不能证明发布者身份。页面信任节点提供的链视图，只加载指纹匹配的 Stories260K 文件，不执行压缩包里的代码。

更大的模型需要更多交易，费用和读取时间都会增长。历史记录能否长期取回也取决于节点和网络，建议保留独立备份。

## 来源与许可

模型和分词器来自 [karpathy/tinyllamas](https://huggingface.co/karpathy/tinyllamas/tree/cbffbc90324256436c13dc6b4592c82c1e716354/stories260K)。浏览器推理参考 [karpathy/llama2.c](https://github.com/karpathy/llama2.c/tree/350e04fe35433e6d2941dce5a1f53308f87058eb)。恢复的 ZIP 内附 NOTICE.txt 和 LICENSE。网页代码及上游许可见 [LICENSE](LICENSE)。

愿星星之火，可以燎原。致敬伟大的去中心化梦想，致敬每一位点火的人。
