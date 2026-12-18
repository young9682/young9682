<h1 align="center">young86</h1>

<p align="center">
  学生开发者 · 大模型、计算集群与软件开发<br>
  Student developer · Large language models, compute clusters and software development
</p>

<p align="center">
  <a href="https://github.com/BBT-Lab">SSPU-AILAB | 超级棒棒糖</a> ·
  <a href="https://github.com/young9682?tab=repositories">公开仓库 / Repositories</a> ·
  <a href="https://gitcode.com/young86y">AtomGit</a> ·
  <a href="https://afdian.com/a/young86">爱发电 / Afdian</a>
</p>

<p align="center">
  <img alt="MoonBit" src="https://img.shields.io/badge/MoonBit-5445A5?style=flat-square">
  <img alt="Kubernetes" src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square">
  <img alt="SQLite" src="https://img.shields.io/badge/SQLite-135A79?style=flat-square">
  <img alt="Rust" src="https://img.shields.io/badge/Rust-8F493F?style=flat-square">
  <img alt="Python" src="https://img.shields.io/badge/Python-3572A5?style=flat-square">
  <img alt="LangChain" src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square">
  <img alt="Django" src="https://img.shields.io/badge/Django-092E20?style=flat-square">
  <img alt="Vue.js" src="https://img.shields.io/badge/Vue.js-287A56?style=flat-square">
</p>

## 关于我 / About

你好，我是 young86。在超级棒棒糖，我们做的项目挺杂，有项目就看谁感兴趣，大家一起做。我平时做得比较多的是大模型、集群和软件开发。我给 Qwen3-8B 配过双卡推理，写过用来排查 Kubernetes 故障的 moonmedic，也做过 EasyClip 这样的桌面小工具。

Hi, I’m young86. At BBT-Lab we work on all sorts of projects. When something catches our interest, we team up to work on it. I spend most of my time on language models, clusters and software development. I’ve configured two-GPU inference for Qwen3-8B, built moonmedic for Kubernetes troubleshooting, and worked on desktop tools like EasyClip.

## 精选项目 / Selected projects

| 项目 · 技术 | 可以从这里开始 |
| --- | --- |
| **[moonmedic](https://github.com/young9682/moonmedic)**<br>MoonBit · Kubernetes | 跟着一次卡住的滚动发布，看工具怎样从集群快照追查原因。[三分钟演示](https://github.com/young9682/moonmedic/blob/main/docs/DEMO.md) |
| **[nl2sql.mbt](https://github.com/young9682/nl2sql.mbt)**<br>MoonBit · SQLite | 对示例订单库问一句“每位用户一共花了多少钱？”，再核对金额和查询语句。[本地示例](https://github.com/young9682/nl2sql.mbt#native-cli-demo) · [同一模型下的方案对照](https://github.com/young9682/nl2sql.mbt#independent-museum-holdout) |
| **[EasyClip](https://github.com/young9682/easyclipo)**<br>Rust · Tauri · React | 在 Windows 上按 `Ctrl+Shift+V`，找回之前复制的代码、链接或图片。[下载安装包](https://github.com/young9682/easyclipo/releases/latest) |
| **[real_data_searcher](https://github.com/young9682/real_data_searcher)**<br>Python · MCP | 把来源网址和要引用的数字交给 `rds verify`，检查原网页是否包含这段文字。[命令示例](https://github.com/young9682/real_data_searcher#readme) |

## 一次没有 Pod 的发布 / A deployment with zero Pods

在 moonmedic 的一个 RKE2 测试案例里，Deployment 要创建 **2 个副本**，现场却连一个 Pod 都没有。ReplicaSet 记录了一条 `FailedCreate` 事件，写明创建一个 Pod 的请求被拒绝了。再看同一份快照，命名空间的 Pod 配额上限就是 **0**。即使没有集群，也能沿着这两条记录复查诊断。[原始快照](https://github.com/young9682/moonmedic/blob/main/eval/fixtures/e01-quota-zero-pods.snapshot.json) · [案例与预期结果](https://github.com/young9682/moonmedic/blob/main/eval/README.md)

## 工程实践 / Engineering notes

- **视频墙控制 · SCP-cv**　我在上海第二工业大学的多媒体显示控制平台里接通了大屏模式切换时的控制指令，又用模拟节点测试设备响应超时后的重试和取消。[功能提交](https://github.com/Qintsg/SCP-cv/commit/07c021ca97fb6ea18ffa8502563d4915b39f5aa6) · [测试提交](https://github.com/Qintsg/SCP-cv/commit/03dbf1ebe293a38be5c62789fdbfd2511679a9a1)
- **双卡推理 · bbt-neko**　我为 Qwen3-8B 编写了 vLLM 部署配置，并在容器里挂载 `/dev/shm`，供双卡张量并行使用。[部署配置](https://github.com/young9682/bbt-neko/commit/9057672e07b4e6038b9886bfa760c8b5b3cdaec0) · [共享内存修改](https://github.com/young9682/bbt-neko/commit/e276edd781903116c0dc16b6bb2ca9e7b2bb9015)

## GitHub 动态 / Activity

<p align="center">
  <a href="https://github.com/search?q=is%3Apr+author%3Ayoung9682&amp;type=pullrequests">
    <img alt="young86 的 GitHub 连续贡献统计" src="https://streak-stats.demolab.com?user=young9682&amp;theme=transparent&amp;hide_border=true">
  </a><br>
  <a href="https://github.com/search?q=is%3Apr+author%3Ayoung9682&amp;type=pullrequests">查看公开 Pull Requests</a>
</p>
