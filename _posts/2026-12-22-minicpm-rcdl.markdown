---
layout: post-codie
title: "给鱼鱼换了个脑子：MiniCPM5 与 Qwen3.5 在 RK3588 上打了一架"
date: 2026-12-22 23:00:00
disqus: true
categories: RK3588&nbsp;LLM
---

> 4B以下第一人：MiniCPM5-2B！

上一篇结束在 12 月 19 日中午：RCDL 32K 跑通，Qwen3.5-2B 在 DSH Web 里 35 秒发表情包。这四天从那之后接着记：QQ 场景表情包循环、一次把云端模型误认成本地模型的乌龙、流式与结构化输出与多序列三项测试、采样参数反复拉锯，然后换 MiniCPM5-2B——先在 RCDL 上自己补 Llama 支持，跑通却慢到不能用；换 open_rknpu2 后工具调用只剩 XML 碎片，为此写了个薄代理，失败两次，最后发现原生解析器一个启动参数就通。回头测 RCDL 0.11.0，Qwen 快得多，采样设对了也不复读，还跑了五组 BFCL。记录症状、根因、实测数字和踩过的坑。

#### 起点：Qwen 的问题不在速度

板子还是 ROCK 5B+（RK3588，16GB，Debian 12 aarch64），agent 框架 DSH 0.2.2-rc.1，本地模型经 OpenAI 兼容接口接入。DSH 的请求形状上一篇摸清了：每轮完整历史 messages 加单独的 tools 数组，工具定义约 39K 字符、近 1 万 token，运行时上下文快照每轮注入，中间还夹着标题生成之类的辅助小请求。

Qwen3.5-2B 在 RCDL 上速度其实不错，发表情包整轮 35 秒。问题是质量：长上下文复读、工具选择犹豫、QQ 场景要在 send_meme 和 qqbot_send_file 两个工具之间跨步时容易循环。结论当时就下了：主要还是模型的问题，工具调用和复读都太差。

MiniCPM5-2B 是候选里工具调用口碑最好的 2B：标准 LlamaForCausalLM 架构（hidden 2048、42 层、vocab 130560），XML 格式工具调用，官方抗复读预设 temperature 1.0 / top_p 0.95 / repetition_penalty 1.05。代价是 RCDL 官方不支持 Llama 架构，issue 里作者也明确说 ggml 后端不在路线图。

等官方还是自己造？答案是自己造。

#### QQ 表情包：Web 通了不等于 QQ 通了

上一篇发表情包是在 DSH Web 里。QQ 场景完全是另一回事：QQ 会话比 Web 多一个 qqbot_send_file 工具，send_meme 的长描述里写明 QQ 必须先搜索、再用 qqbot_send_file 把文件发出去。2B 模型抓不住这条跨工具流程：反复 search、反复 send，把 send_meme 当成 QQ 投递工具，始终不切换。还有选择歧义问题：搜索返回多个候选，模型在选哪个上循环，直到明确告诉它第一个就行才走下去。搜索结果有时不带描述里要求的绝对路径，这个疑点先搁置了，没查到底。

中间还有一次乌龙：QQ 里表情包突然发成功了，一度以为本地模型开窍，结果是新会话没选本地模型，回复的是云端 GLM。教训很直白：验证本地模型之前，先确认会话里选的到底是哪个模型，变聪明了先怀疑选错了。

另外撞上上下文溢出：prompt 28999 token 加 max_tokens 4096 超过 32768，serve 直接 400。serve 侧自动钳制 max_tokens 的想法也先搁置，新会话是现成解法。

#### 采样拉锯：复读和工具调用之间找平衡

上一篇结尾的结论是复读缺重复惩罚。presence_penalty 先拉到 2.0，QQ 复测通了；但作者的 BFCL 数据说 presence_penalty 2.0 会伤工具调用（75.0% 掉到 71.8%），降回 1.0。再往后试了折中组 temperature 0.7 / top_p 0.8 / top_k 20 / presence_penalty 1.0，采纳、回退、再采纳，中间还试过开思考加限制输出长度，最后决定思考先不开、max_tokens 4096、多序列关掉回到单序列——多序列下复读更严重。DSH 配置层带不了采样参数，这一点查过代码确认，采样只能做在 serve 侧，这也是后来请作者加服务端默认采样的原因。

自己的 BFCL 前 100 条当时也跑了：greedy 73、presence 1.0 也是 73、折中组 77，差异在噪声量级，只能说明惩罚没明显伤工具调用。

#### 三项测试：流式、结构化、多序列

12 月 20 日按作者 issue 里的期望逐项测：流式输出通过，结构化输出通过，--sequences 4 多序列通过（墙钟 10.0 秒）。测试结果加 BFCL 表格回帖 issue #5。fork 和提 PR 先不做。Qwen3.5-4B 转换也评估过：转换器能读维度、hidden 2560 没问题，但引擎加载 4B 没验证，估算 w8 约 3.9GB、serve 内存 9 到 10GB、工具表 prefill 三四分钟，先放着。

这几天的总判断没变：Qwen 速度够，工具调用和复读是模型本身的上限，39K 字符的完整工具表对 2B 模型过载——它甚至拿浏览器工具去做数学题。按场景裁剪工具表是共识方向，但 DSH 支不支持还没验证，工具开关插件决定先不装，QQ 提示词里加一句不用浏览器工具顶着。

#### 换模型：MiniCPM5-2B 登场

#### 自建 RCDL 的 Llama 支持：跑通，但慢

改动两处：convert.py 加 Llama 稠密模型转换路径，_chatfmt.py 加 minicpm5 方言（ChatML 轮次、think 块、系统提示里的 tools 块、XML 工具调用解析）。权重走 HF 镜像下载，w8 转换一次成功，产物约 2.4GB。

第一个坑是引擎版本：已装的 RCDL 0.10.x 不支持 qk_norm 标志，合成测试直接失败，只能在板子上从源码构建引擎，二十多分钟。构建完合成聊天答 42、合成工具调用解析正确，看起来一切顺利。

真实 DSH 一上就爆：

```text
NPU allocate 4MB failed
3271 MB held in 5532 buffers
```

根因不是显存不够，是 NPU 的 32 位地址空间上限不到 4GiB。MiniCPM 权重约 2.52GB，加上 32K KV、工具表 prefill 的中间缓冲，地址空间先于内存耗尽。RCDL 文档里其实有 address_space_split 选项，只是 serve 没有暴露。给 serve 加参数、split 设 21，合成 40 工具 9914 token 测试过了；真实 DSH 还失败一次（3912MB / 8777 buffers），再关 prefix-cache、关 npu-attention、加 SSE keepalive、把客户端超时拉到 50 分钟，才终于通。

![RCDL环境下 MiniCPM5-2B 在 DSH 里跑通](../../../../assets/images/dsh-rcdl-minicpm.png)

通是通了，速度没法看：12345679*9 用了 15 分 55 秒，答案 111411111，还是错的（正确 111111111）；发开心表情调用了两次 send_meme、用时 1 分 45 秒，嘴上说发了，图实际没到。工具调用和复读确实比 Qwen 好，但实在是太慢了。

当晚决定：RCDL 版 MiniCPM 权重和源码包全部删除，腾出 24GB，换栈。

#### 换栈 open_rknpu2：聊天思考都好，工具只剩碎片

open_rknpu2_lm_infer 是 Rust 主机加 C++ NPU 算子的开源栈，OpenAI 接口、流式、工具调用、prefix caching 都有预编译 ARM64 包。v0.14.0 加现成的 MiniCPM5-2B W4A8 混合量化包，2.2GB，32K 上下文：

```sh
./open_rknpu2_lm_infer -m./minicpm5-model --ctx-size 32768 serve --port 8001
```

真实 DSH 测试：12345679*9 带思考 13 分 52 秒答对 111111111。思考确实让结果更好，代价是慢，这笔账认了。prefill 约 255 tok/s。

然后发表情包，工具调用塌了。模型明明想调 send_meme，content 里只剩碎片：

```text
name="send_meme"> name="tag">happy
```

没有解析好的 tool_calls。合成 curl 复现：思考先把 200 token 预算吃光，工具文本被截断；在已发布的源码包里 grep 也没找到 function name 的解析逻辑。当时结论下得太快：这个栈没有 MiniCPM5 工具解析器，得自己补。

#### 薄代理：失败两次的花絮

补法选了最轻的：Python 薄代理架在 serve 前面，8002 转 8001，把 XML 碎片解析成 tool_calls，上游强制非流式，再把结果重新拼成 SSE 发给 DSH。DSH 配置 baseURL 改到 8002。

第一次失败很蠢：代理把 stream_options 原样透传给非流式上游，上游回 400：

```text
stream_options requires stream=true
```

剥掉该字段修好。第二次失败更隐蔽：代理要等上游完整响应才发第一个字节，DSH 侧 undici 的 headersTimeout 约 5 分钟先到期，6 分 7 秒整轮作废——而日志里工具其实已经解析成功、搜出了 7 个开心表情候选，只是模型下一步调 send 时路径写错、又吐了 meme_list 碎片，图没送达。给代理加先发响应头加 15 秒 keepalive，合成流式测试通过。

真实复测还是失败：12 分 42 秒，多工具流程在 meme_list 碎片处崩掉，send 那一步始终没走完。代理这条路被判不可靠，建议改 Rust 后端适配。

教训和上一篇一模一样，只是换了个栈：合成测试通过不等于真实流程通过，辅助请求、完整工具表、超时分层，任何一层都能让整轮作废。

#### 根因：原生解析器一直都在

改 Rust 之前先把源码完整克隆下来读。`src/api/tool_parser.rs` 里赫然有 MiniCPM5 XML 解析，照 SGLang 的 MiniCPM5Detector 帧格式写的；CLI 也有现成参数，默认是 tool-call-json，MiniCPM 要显式指定：

```sh
./open_rknpu2_lm_infer -m./minicpm5-model --ctx-size 32768 serve --port 8001 --tool-call-parser minicpm5
```

板子上 v0.14.0 二进制的 --help 确认参数和取值都在。所谓没有解析器，纯粹是启动时没带这个参数。之前 grep 已发布源码包没找到，是因为包里带的源码不全，结论下早了。

切换执行：按端口杀掉 8001 和 8002，带解析器参数重启 serve，合成聊天立刻返回规整的 tool_calls（send_meme，tag=happy，finish_reason=tool_calls），DSH baseURL 改回 8001，重启后 401 健康（loopback 加启动令牌，401 就是活着）。代理进程和脚本全部清理，只保留成功的这部分。

真实结果为准：DSH Web 里发比心表情成功，整轮 8 分 38 秒，1 轮 4 步，缓存命中 75%。MiniCPM 在 open_rknpu2 上聊天、思考、工具调用全通，不需要代理。

![MiniCPM5 在 DSH 里调用 send_meme 发送比心表情，8 分 38 秒](../../../../assets/images/dsh-minicpm-heart.png)

#### 回头测 RCDL 0.11.0：Qwen 快，贪心复读

MiniCPM 这边通了，RCDL 那边也没闲着。作者在 issue #5 回复 0.11.0 已发布，三个修复正中我们的痛点：developer role 按 system 处理、服务端默认采样参数、prompt 提速（作者实测工具表首喂约 49 秒，0.10.1 是 91.5 秒）。MiniCPM5 仍是官方不支持。

连夜升级，第二天核实：板子上 RCDL 0.11.0，旧的本地补丁（serve.py / convert.py / _chatfmt.py）备份在单独目录。停掉 MiniCPM，起 RCDL Qwen：

```sh
python -m rcdl.llm.serve qwen3.5-2b-w8 --port 8001 --max-context 32768
```

合成 send_meme 4.851 秒解析正确。真实 DSH 发表情 1 分 31 秒成功，比 MiniCPM 的 8 分 38 秒快得多。速度账 Qwen 完胜。

但接着聊天复读严重。查 serve 日志只有客户端断开的 BrokenPipe 堆栈，没有采样记录——根因是升级把旧的本地采样补丁覆盖了，serve 回到默认贪心、无任何惩罚。DSH 配置层带不了采样参数，上一篇就确认过；0.11.0 的服务端默认采样正是为这个加的，--help 核实参数齐全：

```sh
python -m rcdl.llm.serve qwen3.5-2b-w8 --port 8001 --max-context 32768 \
  --temperature 0.7 --top-p 0.8 --top-k 20 \
  --presence-penalty 1.0 --repetition-penalty 1.05
```

![RCDL环境下 Qwen3.5 复读](../../../../assets/images/dsh-qwen-tool-repeat.png)

重启后真实复测：Web 聊天不再复读。QQ 场景引导它用 qqbot_send_file 仍失败并复读——QQ 会话比 Web 多一个 qqbot_send_file 工具，send_meme 的长描述里写了 QQ 必须改用它，但 2B 模型在更长的工具表里抓不住这条。Web 稳定不等于 QQ 稳定。

![Qwen3.5 在 DSH 里发送比心表情](../../../../assets/images/dsh-qwen-meme-heart.png)

#### BFCL 五组采样对比

关贪心、加重复惩罚会不会伤工具调用？口说无凭，停掉 serve 和 DSH，跑 BFCL simple 前 100 条，五组参数、每组单跑、函数名匹配计分、max_tokens 256：

| 预设 | 参数 | 通过 | 用时 |
|---|---|---:|---:|
| greedy | temp 0 | 73/100 | 562.7s |
| temp0+pp1 | temp 0, presence 1.0 | 73/100 | 572.8s |
| compromise | temp 0.7, top_p 0.8, top_k 20, presence 1.0 | 77/100 | 538.1s |
| current | compromise + repetition 1.05 | 81/100 | 513.0s |
| MiniCPM 预设 | temp 1.0, top_p 0.95, repetition 1.05 | 76/100 | 562.9s |

current 组最好也最快。repetition_penalty 1.05 在这个样本里没伤工具调用，反而加分。当然单跑有采样方差，100 条也只是函数名匹配，不测参数正确性，结论只够支撑当前选择，不够写进教科书。作者之前测 presence_penalty 2.0 会掉工具调用（75.0% 到 71.8%），所以惩罚别拉满，1.0 加 repetition 1.05 是目前的平衡点。

结果连同 MiniCPM 跑通经历和版本注意事项回帖 issue #5，然后关闭。这一页翻过去了。

![MiniCPM5 在 DSH 里调用 qqbot_send_file 发送表情成功](../../../../assets/images/dsh-minicpm-qq.jpg)

#### 0.12.0：先不升级

RCDL 0.12.0 和 0.11.0 同日发布。相关改进：模型加载快 5 到 9 倍（Qwen3.5-0.8B 缓存加载 9 秒到 1.0 秒），Qwen3.5-2B 的 4096 token prompt 11.8 秒到 10.7 秒，生成不变或加 1% 到 4%，结果逐位一致，内存峰值更低。其余主要是 RK3576 支持和 RGA 修复。MiniCPM5 仍不在官方支持名单。

按新版本适配 MiniCPM 会不会更快、更省内存？加载和 prompt 的 CPU 部分会，内存峰值会低一点；但 MiniCPM 的主要瓶颈是 NPU 地址空间和生成速度，0.12.0 没动这两块，不会从 8 分钟变 1 分钟。决定先不升级，serve 切回 open_rknpu2 的 MiniCPM5，DSH 一起起，401 健康。工具质量优先，速度让 Qwen 线以后再说。

#### 踩坑合集

- 合成测试不等于真实流程：代理合成流式通过，真实多工具 12 分 42 秒崩；RCDL MiniCPM 合成工具调用通过，真实 DSH 地址空间爆。每一层超时、辅助请求、完整工具表都要在真实形状下验。
- 结论下太快：grep 不全的源码包就断言没有解析器，白写两天代理。先读完整源码和 --help，再自己造。
- 升级覆盖本地补丁：RCDL 升级后采样补丁没了，贪心复读，日志里还看不出来。补丁先备份，升级后逐项核对版本、备份、健康状态。
- 超时是分层的：pi-ai 的 streamIdleTimeout、undici 的 headersTimeout、serve 自己的队列，任何一层先到期整轮作废；SSE keepalive 注释重置不了 pi-ai 的看门狗。
- SSH 频率：批量远程操作合并到一个会话，断连后先确认进程真实状态再重试，重启命令中途断开时 serve 其实已经起来了。
- 数字别张冠李戴：open_rknpu2 长上下文表里 32K prefill 115 tok/s 是 Qwen3.5-4B 的，MiniCPM 公布的只有 pp4096=173.6 tok/s。

#### 验收表

| 检查项 | 方法 | 结果 |
|---|---|---|
| QQ 表情包跨工具 | 真实 QQ 会话 | 循环，引导加指定第一个才通 |
| 流式/结构化/多序列 | 逐项实测 12-20 | 全部通过 |
| MiniCPM RCDL 自建 | 真实 DSH 数学题 | 15 分 55 秒答错，权重删除 |
| MiniCPM open_rknpu2 数学 | 真实 DSH 带思考 | 13 分 52 秒答对 |
| MiniCPM 工具调用（无解析器参数） | 真实 DSH 发表情 | 只剩 XML 碎片 |
| 薄代理 | 真实 DSH 多工具 | 12 分 42 秒崩，已清理 |
| MiniCPM 原生解析器 | 真实 DSH 发表情 | 8 分 38 秒成功，缓存命中 75% |
| Qwen RCDL 0.11.0 发表情 | 真实 DSH | 1 分 31 秒成功 |
| Qwen 采样 current 组 | 真实 DSH Web 聊天 | 不再复读；QQ 多工具仍复读 |
| BFCL 五组 | 前 100 条函数名匹配 | current 81/100 最佳，513.0s |
| RCDL 0.12.0 | 读 CHANGELOG 评估 | 先不升级，serve 回 MiniCPM |

***

#### Reference:
- RCDL: https://github.com/ruisv/rcdl
- RCDL issue #5: https://github.com/ruisv/rcdl/issues/5
- open_rknpu2_lm_infer: https://github.com/happyme531/open_rknpu2_lm_infer

__本文命令与数字均来自真实执行记录，BFCL 为单跑结果存在采样方差；涉及账号与地址处已占位符化。__

#### 落款:
本文由 AI 助手根据会话记录整理，命令与输出经人工核对。
*2026-12-22*
