## Hi there 👋

I like software whose claims can be checked by a machine. My recent work is
three small, well-tested libraries built around that idea.

### [heisenloop](https://github.com/lu666by/heisenloop) · deterministic simulation testing for asyncio

Runs unmodified asyncio code in a seeded world with virtual time, a faulty
network, crashing nodes, lossy disks and lying clocks. Every failure replays
from one integer, and a linearizability checker turns the history of client
operations into a verdict.

### [nanoserve](https://github.com/lu666by/nanoserve) · a small LLM inference engine

PagedAttention, prefix caching, continuous batching with chunked prefill,
speculative decoding and an OpenAI-compatible streaming server, in plain
PyTorch that runs on a laptop CPU. Differential-tested against Hugging Face
`transformers`; about 3× the throughput of static batching on the same
hardware.

### [whichmodel](https://github.com/lu666by/whichmodel) · is that API serving the model it claims?

Reads the tokenizer off the bill, tests whether an endpoint samples like the
reference model (MMD with exact permutation p-values), and checks protocol
conformance, billing and latency. Its CI audits nanoserve serving real
checkpoints, including one that pretends to be a smaller model.

**Tools I reach for:** Python, asyncio, PyTorch, statistical testing,
differential and property-based testing, GitHub Actions.

<details>
<summary>中文简介</summary>

我喜欢"能被机器检验"的软件。最近做了三个围绕这个想法、测试完整的库：

* **heisenloop**：asyncio 的确定性模拟测试。在带种子的模拟世界里运行未经修改的 asyncio 代码：虚拟时间、故障网络、节点崩溃、磁盘丢写、时钟漂移。任何失败都能用一个整数重放，并由线性一致性检查器判定客户端操作历史是否正确。
* **nanoserve**：一个小而可读的大模型推理引擎。PagedAttention、前缀缓存、连续批处理与分块预填充、投机解码、OpenAI 兼容的流式服务，纯 PyTorch，笔记本 CPU 就能跑；与 Hugging Face `transformers` 逐 token 对拍，同样硬件下吞吐约为静态批处理的 3 倍。
* **whichmodel**：检测 API 背后是不是它声称的模型。从账单读出分词器指纹，用 MMD 置换检验判断采样分布是否一致，并检查协议实现、计费和延迟；它的 CI 会审计 nanoserve 跑的真实模型，其中一个是冒充小模型的大模型。

</details>
