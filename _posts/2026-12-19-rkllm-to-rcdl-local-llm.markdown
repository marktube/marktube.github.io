---
layout: post-codie
title: "短上下文真的太难了：从 RKLLM 16K 到 RCDL 32K，本地大模型一周折腾记"
date: 2026-12-19 03:00:00
disqus: true
categories: RK3588&nbsp;LLM
---

> 朝菌不知晦朔，蟪蛄不知春秋，此小大之辩也

这一周在 ROCK 5B+ 上给本地 agent 框架 DSH 换本地大模型后端：先是 RKLLM 的 Qwen3-1.7B 16K 上下文，流式、增量喂法、工具调用解析一路补齐，最后卡死在工具表压缩上；然后换到开源 NPU 栈 RCDL，自己转换 Qwen3.5-2B，32K 上下文一次跑通表情包工具调用。记录全过程的症状、根因和实测数字。

#### 起点：16K 上下文的 Qwen3-1.7B

板子是 ROCK 5B+（RK3588，16GB，Debian 12 aarch64）。本地模型选的是 Qwen3-1.7B w8a8，上下文 16384——这是 RKLLM 能拿到的最大上下文，toolkit 的 max_context 上限就是 16384，倍数也好、换机器自转换也好，都突破不了。

DSH 的请求形状很快就摸清了：每轮把完整历史 messages 和单独的 tools 数组一起发过来，工具定义本身约 39K 字符、近 1 万 token。16K 窗口里，工具表就占了六成。

#### 流式输出和一个自己挖的坑

流式本身服务端早就能跑，补的是 OpenAI 兼容细节：`stream_options.include_usage` 的 usage 尾包、首个 delta 带 role、TCP_NODELAY 防小包合并。

真正的坑在 usage 估算。压缩长历史那轮推理其实跑完了，prefill 13,104 token 装得下窗口，但服务端上报的 prompt_tokens 是按字符数除以 2 估的 21,507，客户端信任上报值，直接判 CONTEXT_WINDOW_EXCEEDED 把整轮作废。DSH 风格 prompt 实测约 3.25 字符/token。后来改成读 runtime 的 perf 统计上报精确 token 数——官方头文件里就有，不用猜。

#### 增量喂法：读官方文档救命

第一版服务端每轮把完整历史拼成 ChatML 喂进去，首 token 要等 6 分钟。先试了 prompt cache 复用，模拟测试漂亮，真实 DSH 流程里被辅助小请求把缓存顶掉，还是全量重喂。

转折点是把官方 runtime 仓库的文档和 server demo 完整读了一遍：官方 demo 根本不喂完整历史，只喂新增的 user/tool 消息原文，system 和 tools 用 `rkllm_set_function_tools` 一次性配置，`keep_history=1`。按官方增量喂法重写服务端后，真实会话第二轮 prefill 只剩 102 token，完整证明一次输出，不再截断。

教训写在前面：先看官方仓库做了什么，再决定自己补什么，不要重复造层。

#### 工具表压缩：16K 的死结

让模型发表情包时问题爆发。工具定义 39K 字符完整喂入直接溢出 16K，运行时返回空响应。只能压缩工具表：剥掉描述、参数说明，只留名字和类型。

压缩剥掉的恰好是模型最需要的信息：

```text
action 枚举被剥掉 -> 模型猜 action="random" -> 报错 action must be one of ["search","send"] -> 原样重试，循环
tag 分类表被剥掉 -> 模型猜 tag="heart" -> 不合法 -> 原样重试，循环
packId 说明被剥掉 -> 模型幻觉 packId="1" -> 图库不存在 -> 循环
```

小模型不会从工具报错里学习，只会重复同样的参数。保留枚举、保留 send_meme 描述、服务端清洗参数，一项项补，始终是在 16K 的框里拆东墙补西墙。那天晚上的结论只有一句：短上下文真的太难了。

#### 换路：RCDL 开源 NPU 栈

长上下文的选项都查了一遍：llama.cpp CPU 版能跑 32K，但 CPU 负担太重；RKLLM 自转换突破不了 16384 上限；社区 rk-llama.cpp 的 NPU 后端 Q4 性能差还崩。最后选了 RCDL——自研开源 NPU 栈，直接驱动开源的 rknpu 内核驱动，不用闭源 runtime，上下文加载时设定，能到 32K 甚至 64K。

在仓库提了 issue 问 2B 支持和 ggml 后端，作者当晚回复：转换器和引擎已经支持 Qwen3.5-2B W8，ggml 后端不在路线图，建议 agent 直接接 `rcdl.llm.serve` 的 OpenAI 接口，并希望我们用真实工具定义测首 token 和工具调用。

#### 自己转换 Qwen3.5-2B

不等官方模型包，自己动手：

```sh
conda create -n rcdl -c https://mirrors.ruis.ai/conda -c conda-forge rcdl tokenizers pillow huggingface_hub
python -m rcdl.llm.convert Qwen3.5-2B qwen3.5-2b-w8 --precision w8
python -m rcdl.llm.draft_vocab qwen3.5-2b-w8
python -m rcdl.llm.serve qwen3.5-2b-w8 --port 8001 --max-context 32768
```

实测：原始权重 4.3GB，转换 472 秒，产物 1.95GB int8；草稿词表 65536 token，生成 36 分钟。短对话 17+25 答 42 用 3.2 秒；合成的 send_meme 工具调用 4.2 秒返回解析好的 tool_calls，枚举填对。

#### 真实接入：developer role 拦路

DSH 第一次真实请求直接 400：

```text
400: {"message":"each message needs a role of system, user, assistant or tool","type":"invalid_request_error"}
```

查客户端代码确认：模型声明 reasoning 且 compat 允许时，agent-instructions 以 developer role 发送，serve 只认四种 role。配置层关掉 supportsDeveloperRole 降级成 system，绕过。

#### 跑通：35 秒发表情包

工具定义约 39K 字符完整喂入不裁剪。首轮首 token 约 45 秒、整轮 2 分 5 秒；工具定义进入保存上下文后，新会话发表情包整轮 35 秒，输出 13–14 tok/s，表情包实际发送成功。

![DSH 里 qwen3.5-2b-w8 调用 dsh-meme 发送比心表情](../../../../assets/images/dsh-meme-heart.png)

![DSH 会话统计：首 token 平均 44.8 秒，输出 14 tok/s](../../../../assets/images/dsh-ttft-stats.png)

长上下文单独测：直连 serve 喂 15,005 token 文本，中间埋一个数字，81.7 秒找对。

#### 复读：缺的是重复惩罚

长上下文第二轮出现复读循环：模型推导出正确答案后反复重复同一段推导。对照测试直连 serve：temperature 0 带 presence_penalty 2.0 不复读且答对，temperature 1 同参数也不复读。问题不在 greedy 本身，在缺重复惩罚；而 agent 框架不传采样参数、配置层也带不了，只能请 serve 加服务端默认采样选项。这两条缺口（developer role、默认采样）已回帖 issue。

![DSH 会话复读](../../../../assets/images/dsh-keep-repeat.png)

#### 验收表

| 检查项 | 方法 | 结果 |
|---|---|---|
| 转换 | convert + draft_vocab | 1.95GB，472 秒 + 36 分钟 |
| 短对话 | curl 直连 serve | 42，3.2 秒 |
| 工具调用（合成） | curl 带 tools | tool_calls 解析正确，4.2 秒 |
| DSH 真实首轮 | 完整工具定义 | 首 token 约 45 秒，整轮 2 分 5 秒 |
| 发表情包 | DSH 新会话 | 35 秒成功，13–14 tok/s |
| 长上下文 | 15,005 token 找数字 | 81.7 秒答对 |

***

#### Reference:
- RCDL: https://github.com/ruisv/rcdl
- RCDL issue #5: https://github.com/ruisv/rcdl/issues/5
- airockchip/rknn-llm #543: https://github.com/airockchip/rknn-llm/issues/543

__本文命令与数字均来自真实执行记录；涉及账号与地址处已占位符化。__

#### 落款:
本文由 AI 助手根据会话记录整理，命令与输出经人工核对。
*2026-12-19*
