### Hi, I'm Bojiang 👋

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&duration=2800&pause=1000&color=2F81F7&vCenter=true&width=560&height=32&lines=LLM+inference+infra+%C2%B7+vLLM+%C2%B7+SGLang+%C2%B7+Dynamo+%C2%B7+llm-d;Local+AI%3A+vLLM+on+DGX+Spark+and+RTX-class+GPUs;KV-cache-aware+routing+on+Kubernetes" alt="LLM inference infra: vLLM, SGLang, NVIDIA Dynamo, llm-d. Local AI with vLLM on DGX Spark. KV-cache-aware routing on Kubernetes." />

Infra platform engineer in the SF Bay Area, working on Kubernetes and large-scale data infrastructure.
Outside work I contribute to open-source LLM inference engines and serving stacks: **vLLM**, **SGLang**, **NVIDIA Dynamo** and **llm-d**.
Lately most of my time goes into the vLLM community, especially the [Local AI SIG](https://discuss.vllm.ai/t/help-build-the-local-ai-community-in-vllm/3131): running vLLM well on DGX Spark and RTX-class GPUs, tested on my own dual-Spark setup.

M.S. ECE, Carnegie Mellon · undergrad at UIUC.

#### Open source

Merged PRs&nbsp; <a href="https://github.com/search?q=org%3Avllm-project+author%3Abojiang-li+is%3Apr+is%3Amerged&type=pullrequests"><img src="https://img.shields.io/github/issues-search?query=org%3Avllm-project%20author%3Abojiang-li%20is%3Apr%20is%3Amerged&label=vLLM&style=flat-square&labelColor=30363d&color=30A2FF" alt="vLLM: merged PRs"></a> <a href="https://github.com/sgl-project/sglang/pulls?q=is%3Apr+author%3Abojiang-li+is%3Amerged"><img src="https://img.shields.io/github/issues-search?query=repo%3Asgl-project/sglang%20author%3Abojiang-li%20is%3Apr%20is%3Amerged&label=SGLang&style=flat-square&labelColor=30363d&color=F0883E" alt="SGLang: merged PRs"></a> <a href="https://github.com/ai-dynamo/dynamo/pulls?q=is%3Apr+author%3Abojiang-li+is%3Amerged"><img src="https://img.shields.io/github/issues-search?query=repo%3Aai-dynamo/dynamo%20author%3Abojiang-li%20is%3Apr%20is%3Amerged&label=NVIDIA%20Dynamo&style=flat-square&labelColor=30363d&color=76B900" alt="NVIDIA Dynamo: merged PRs"></a> <a href="https://github.com/search?q=org%3Allm-d+org%3Allm-d-incubation+author%3Abojiang-li+is%3Apr+is%3Amerged&type=pullrequests"><img src="https://img.shields.io/github/issues-search?query=org%3Allm-d%20org%3Allm-d-incubation%20author%3Abojiang-li%20is%3Apr%20is%3Amerged&label=llm-d&style=flat-square&labelColor=30363d&color=A371F7" alt="llm-d: merged PRs"></a>

<sub>Also merged in <a href="https://github.com/NVIDIA-NeMo/Megatron-Bridge/pull/7168">NVIDIA Megatron-Bridge</a> and <a href="https://github.com/radixark/miles/pull/3246">Miles</a> · <a href="https://github.com/search?q=author%3Abojiang-li+is%3Apr+is%3Amerged&type=pullrequests">all merged PRs →</a></sub>

**[vLLM](https://github.com/vllm-project)**: vllm, vllm-omni, production-stack
- [#59573](https://github.com/vllm-project/vllm/pull/59573) KV offload: preserve other writers' temp files on open failure
- [production-stack #1142](https://github.com/vllm-project/production-stack/pull/1142) match KEDA scalers to enabled model deployments
- [vllm-omni #7343](https://github.com/vllm-project/vllm-omni/pull/7343), [#7536](https://github.com/vllm-project/vllm-omni/pull/7536) dual DGX Spark MiniMax-H3 results and Spark FP8 guidance (docs)

**[SGLang](https://github.com/sgl-project/sglang)**
- [#55063](https://github.com/sgl-project/sglang/pull/55063) router: strict local OpenAI lowering for gateway deployments
- [#39482](https://github.com/sgl-project/sglang/pull/39482) include SM121 (DGX Spark / GB10) in DeepGEMM packed-scale selection
- [#39534](https://github.com/sgl-project/sglang/pull/39534) aggregate all IPC weight update responses

**[NVIDIA Dynamo](https://github.com/ai-dynamo/dynamo)**: credited in the [v1.6.0](https://docs.nvidia.com/dynamo/reference/releases/v1-6-0#open-source-contributions-and-new-contributors) (new contributor) and [v1.7.0](https://docs.nvidia.com/dynamo/reference/releases/v1-7-0#open-source-contributions-and-new-contributors) GA release notes

<details>
<summary>Merged PRs across the KV router, multimodal / NIXL path, embedding cache, SGLang backend and operator</summary>

| Area | Merged PRs |
|---|---|
| **KV router** | [#14994](https://github.com/ai-dynamo/dynamo/pull/14994) cancel selection operations, preserve missing load costs<br>[#15010](https://github.com/ai-dynamo/dynamo/pull/15010) reconcile worker topology at publication<br>[#16366](https://github.com/ai-dynamo/dynamo/pull/16366) reject overflowing worker rank ranges<br>[#15473](https://github.com/ai-dynamo/dynamo/pull/15473) reject unrepresentable TTL durations |
| **Multimodal / NIXL** | [#15482](https://github.com/ai-dynamo/dynamo/pull/15482) restore NIXL buffers after batch preparation failures<br>[#15498](https://github.com/ai-dynamo/dynamo/pull/15498) prevent ring buffer rewrap over live allocations<br>[#15500](https://github.com/ai-dynamo/dynamo/pull/15500) release resources after failed transfer preparation<br>[#20012](https://github.com/ai-dynamo/dynamo/pull/20012) include the final sampled source frame in video metadata |
| **SGLang backend** | [#19963](https://github.com/ai-dynamo/dynamo/pull/19963) explain gateway settings when forward pass metrics are enabled |
| **Embedding cache** | [#15497](https://github.com/ai-dynamo/dynamo/pull/15497) avoid scanning all keys during embedding admission |
| **Operator / container** | [#14922](https://github.com/ai-dynamo/dynamo/pull/14922) discover pull secrets for init containers<br>[#14820](https://github.com/ai-dynamo/dynamo/pull/14820) use root cache for user overrides with a group |

</details>

**[llm-d](https://github.com/llm-d)**: router, modelservice, inference-sim and autoscaling, including typed SGLang KV-event decoding, KV-event cold replay, endpoint-subset caching and Helm chart fixes ([all PRs](https://github.com/search?q=org%3Allm-d+org%3Allm-d-incubation+author%3Abojiang-li+is%3Apr+is%3Amerged&type=pullrequests))


#### Projects

**[muse-spark-h200-kernels](https://github.com/bojiang-li/muse-spark-h200-kernels)**: my kernels for the Muse Spark Open Kernel Challenge (Meta × Paradigm) on one H200. The decode layer runs 1.33× faster than SGLang's own kernels; a CUDA decode-attention kernel for a paged FP8 KV cache reaches ~3.1 TB/s at 80K context.

---

Reach me: [bli314159@gmail.com](mailto:bli314159@gmail.com)
