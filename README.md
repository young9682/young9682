# 你好，我是 young86

[SSPU-AILAB | 超级棒棒糖](https://github.com/BBT-Lab)

我用 MoonBit 写过两个工具。在 moonmedic 里，一次故障可以用快照重放。在 nl2sql.mbt 里，一个答案可以用 SQL 核对。

## 代表作

### moonmedic · Kubernetes 故障诊断

一次发布后，一个 Pod 都没创建，该从哪里查起？moonmedic 能把 ReplicaSet 的创建失败事件和命名空间的配额用量对起来，解释是哪项限制挡住了发布。仓库里有从真实集群采集的快照，可以在本地回放。[三分钟演示](https://github.com/young9682/moonmedic/blob/main/docs/DEMO.md) · [故障案例](https://github.com/young9682/moonmedic/blob/main/eval/README.md)

### nl2sql.mbt · 用自然语言查 SQLite

问一句“每位用户一共花了多少钱？”，工具会核对数据库里有哪些表和字段，再执行只读查询，把结果、SQL 和参数一起返回。我也用同一个模型做过对照实验，比较先生成查询计划和直接生成 SQL 的答题表现。[本地示例](https://github.com/young9682/nl2sql.mbt#native-cli-demo) · [对照评测](https://github.com/young9682/nl2sql.mbt#independent-museum-holdout)

## 其他实践

- **SCP-cv** 是上海第二工业大学的多媒体显示控制平台。我接通了大屏模式切换时的视频墙控制指令，并用模拟节点测试了设备响应超时后的重试和取消。[功能提交](https://github.com/Qintsg/SCP-cv/commit/07c021ca97fb6ea18ffa8502563d4915b39f5aa6) · [测试提交](https://github.com/Qintsg/SCP-cv/commit/03dbf1ebe293a38be5c62789fdbfd2511679a9a1)
- **bbt-neko** 里，我为 Qwen3-8B 编写了 vLLM 部署配置，并为双卡张量并行补上了共享内存挂载。[部署配置](https://github.com/young9682/bbt-neko/commit/9057672e07b4e6038b9886bfa760c8b5b3cdaec0) · [双卡修复](https://github.com/young9682/bbt-neko/commit/e276edd781903116c0dc16b6bb2ca9e7b2bb9015)
