### Hi, I'm Bojiang

Infra platform engineer in the SF Bay Area, working on Kubernetes and large-scale data infrastructure at Amplitude.
Outside work I contribute to open-source LLM inference serving, mostly the KV-aware router and multimodal data path in NVIDIA Dynamo.

M.S. ECE, Carnegie Mellon · undergrad at UIUC.

#### Open source

**[NVIDIA Dynamo](https://github.com/ai-dynamo/dynamo)**: datacenter-scale distributed inference serving framework

10 merged PRs · credited in the [v1.6.0](https://docs.nvidia.com/dynamo/reference/releases/v1-6-0#open-source-contributions-and-new-contributors) (new contributor) and [v1.7.0](https://docs.nvidia.com/dynamo/reference/releases/v1-7-0#open-source-contributions-and-new-contributors) GA release notes

| Area | Merged PRs |
|---|---|
| **KV router** | [#14994](https://github.com/ai-dynamo/dynamo/pull/14994) cancel selection operations, preserve missing load costs<br>[#15010](https://github.com/ai-dynamo/dynamo/pull/15010) reconcile worker topology at publication<br>[#16366](https://github.com/ai-dynamo/dynamo/pull/16366) reject overflowing worker rank ranges<br>[#15473](https://github.com/ai-dynamo/dynamo/pull/15473) reject unrepresentable TTL durations |
| **Multimodal / NIXL** | [#15482](https://github.com/ai-dynamo/dynamo/pull/15482) restore NIXL buffers after batch preparation failures<br>[#15498](https://github.com/ai-dynamo/dynamo/pull/15498) prevent ring buffer rewrap over live allocations<br>[#15500](https://github.com/ai-dynamo/dynamo/pull/15500) release resources after failed transfer preparation |
| **Embedding cache** | [#15497](https://github.com/ai-dynamo/dynamo/pull/15497) avoid scanning all keys during embedding admission |
| **Operator / container** | [#14922](https://github.com/ai-dynamo/dynamo/pull/14922) discover pull secrets for init containers<br>[#14820](https://github.com/ai-dynamo/dynamo/pull/14820) use root cache for user overrides with a group |

#### Stack

Python · Go · Rust · Kubernetes (GKE, EKS, Karpenter) · Terraform / Terragrunt / OpenTofu

---

Day-job and other open-source work: [@bojiang3](https://github.com/bojiang3) · [bojiangli.com](https://bojiangli.com)
