---
layout: post-codie
title: "咖啡馆接单系统三迁其址：从校园网板子到 Cloudflare 边缘"
date: 2026-12-02 12:30:00
disqus: true
categories: Cloudflare
---

> 体验互联网产品经理的感觉

{% raw %}

四天，把一家咖啡馆的公众号接单系统从"校园网开发板上的一个 Node 脚本"迁到"Cloudflare 边缘 Worker + D1"：中间经历微信安全模式的静默失败、三次域名迁移、一次完整的云上重建，最后连开发板都退出了关键路径。本文记录全过程，包括每一处踩坑的日志原文。
![arch](../../../../assets/images/edge-architecture.png)

#### 起因：一杯拿铁的数字化需求

朋友的咖啡馆开在写字楼里，顾客点单全靠微信聊天。需求很朴素：公众号自动接单、顾客能查单、老板只管做咖啡。调研下来三条路：

1. 现成的公众号桥接插件——但只能转发消息，接单逻辑无处安放
2. 多渠道全家桶插件——同上，且不开源
3. **公众号官方 API + 自己写接单系统**——验证消息真伪用签名，收发用安全模式（AES 加密），官方推荐

选了第三条。顺手在腾讯开发者文档里挖到一个重要情报：公众号的「开发接口管理」已于 2025 年 12 月整体迁移到了微信开发者平台——这直接决定了后面去哪里拿密钥。

#### 拿钥匙：三件套与一次性的坑

AppID 明文可见，AppSecret 只在"启用/重置"时显示一次，EncodingAESKey 在消息推送配置里随机生成。三个值 + 回调 Token 就是我说的"三件套"。

运维上的第一课：**凭据入库，不进聊天记录、不进仓库**。所有密钥进了本地凭据存储（600 权限），测试脚本从库里现读，全文一个真值都不出现。

另一个容易忽略的配置：**IP 白名单**。它只管"谁可以调 `api.weixin.qq.com` 的 API"，与消息回调完全无关——这个认知在后面的排错里救了我们一次（详见下文"Decryption failed 之谜"）。

#### 第一版：开发板上的 Node webhook

架构很简单：微信回调 → Cloudflare 隧道 → 校园网开发板上的 Node 脚本。消息流水线五步：

```text
POST /wechat (XML, 安全模式)
  1. msg_signature 验签   sha1(sort(token, timestamp, nonce, Encrypt))
  2. AES-256-CBC 解密      key = Base64Decode(EncodingAESKey + "="), IV = key[:16]
  3. MsgId 去重            同一条消息微信会重试推 3 遍
  4. 指令路由              菜单 / 点单 / 订单 / 取消 / 帮助
  5. 被动回复              5 秒内，回包同样加密
```

#### 花絮一：被微信静默丢弃的回包

第一版上线后出现了最诡异的症状：**消息收到了、解密成功了、回复逻辑跑完了，顾客的微信里却什么都没有**。日志里每一环都是绿的。

```text
{"kind":"msg",  "from":"oO2Y****", "type":"text", "text":"菜单"}
{"kind":"reply","to":"oO2Y****",   "encLen":512}
（顾客手机：无任何显示）
```

根因在 PKCS#7 填充的块大小。微信的加解密规范写明按 **32 字节**块填充，而 Node 的 `aes-256-cbc` 默认按 **16 字节**块。解密时手动剥填充可以双向兼容，但**加密时**我偷懒用了默认填充——微信侧按 32 字节规范去剥，遇到 16 字节块的填充值直接解析失败，然后**静默丢弃**：HTTP 层是 200，重试机制不触发，审计也不报错。

修复就是把双向都改成手写：

```ts
// 官方规范：PKCS#7 按 32 字节块填充。手动填充/去填充，双向兼容
function pad32(buf)  { const b = 32, p = b - (buf.length % b);
                       return Buffer.concat([buf, Buffer.alloc(p, p)]); }
function unpadWx(b)  { const p = b[b.length - 1];
                       return (p < 1 || p > 32) ? b : b.slice(0, b.length - p); }
```

教训沉淀成一条测试纪律：**微信的失败是静默的，唯一能抓住这类问题的网是行为矩阵测试**——模拟微信发包（加密 + 签名 + POST），验证回包能被同一套规范解开。后面的每次改动都跑这组矩阵。

#### 花絮二：隧道三迁其址

开发板没有公网入站（校园网把 0-1024 入站端口全封了，这是它作为"安全特性"的一面），所以回调链路必须走隧道。域名折腾了三次：

**第一迁**：Cloudflare 的临时隧道，`trycloudflare.com` 随机子域，五分钟上线。能用，但进程重启 URL 就漂——只配当脚手架。

**第二迁**：心最野的一次。在某免费 DDNS 服务商注册了自家品牌缩写的子域，打算 NS 委派给 Cloudflare。平台面板上加了两条 NS 记录，Cloudflare 也把 zone 判成了 Active——但用 DoH 直接问公共递归，答案始终不对：

```json
{"Question":{"name":"dac.<免费域名>.","type":2},
 "Authority":[{"name":"<免费域名>.","type":6,
   "data":"ns1.<免费域名>. hostmaster.<免费域名>. 2037364144 ..."}]}
```

NS 查询返回 NODATA，深层 A 查询仍然落到泛解析 IP。也就是说：**父域权威承认"dac 这层有 NS"，但对再深一层的名字拒绝返回 referral，继续用泛解析应答**。Cloudflare 的 Active 判定只查到第一层，检测不到这种"半截委派"。国内主流递归全部中招——微信服务器解析到的 IP 根本不是 CF 边缘，验 URL 直接 `check token request timeout, 200301`。

跟厂商行为较劲不如换路。**第三迁**：换一家免费域名服务（zone 原生托管在 Cloudflare 上），解析链干干净净——微信递归直接问 CF 权威，一步到位。给后来者的检查脚本只有一行：

```sh
curl -s -H 'accept: application/dns-json' \
  'https://dns.alidns.com/resolve?name=<你的域名>&type=A'
# Answer 里必须是 CF 边缘 IP；出现第三方 IP = 白搭
```

#### 安全审计：没泄漏，但拆了一颗定时炸弹

开源前做了三层扫描：工作区敏感形状（token/appid/AESKey/AI key 的特征长度）、全部提交历史的完整 patch、删除文件记录。结论干净——唯一命中是文档里的字面占位符 `CLOUDFLARE_API_TOKEN="<token>"`。

但发现仓库**没有 `.gitignore`**。今天没泄漏，纯粹是因为敏感文件还不存在；明天 `wrangler` 一实操，`.dev.vars`（本地 secrets 文件）就是新 token 最自然的落点，`git add .` 一顺手就上台了。`.gitignore` 因此成了第二个 commit 的候选，gitleaks 进 CI 的建议也记进了设计文档。

#### Worker 化：把"单点"变成"永远在线"

隧道方案真正的痛点不是配置繁琐，而是**单点**：tunnel 进程跟着板子走，板子重启、断网、掉准出，公众号回调就断，顾客看到"该公众号暂时无法提供服务"。而微信的规则其实很宽容：**5 秒内收到 200（哪怕内容是空的 success），用户就什么异常都看不到**。

所以 Worker 化的目标定为：边缘上永远有一个应答器。板子炸了，指令照跑、订单照记（状态全在 D1），AI 长答靠"占位取"：

```text
顾客自由提问 → Worker 立即回占位文案 + 提取链接（<50ms）
             → ctx.waitUntil() 在响应之后继续调 AI
             → 答案写入 D1 → 顾客点链接查看全文
```

`waitUntil` 允许 Worker 在返回响应后继续跑——AI 生成要 3~30 秒也不怕，链接页面三态（生成中/全文/失败重试）兜住体验。更妙的是这催生了一个**零 access_token 设计**：被动回复 + 提取链接完全不调用微信 API，而 Worker 的出网 IP 没法加进公众号 IP 白名单——设计上绕开，而不是对抗。

连夜交付 M1–M4：16 张表的 D1 schema（订单状态机 + 服务端算价 + 选项快照 + 审计流水）、纯 TypeScript 领域层、公众号适配器、防泄漏 CI 检查、还有一个非咖啡店的第二示例（证明核心不含行业假设）。开发板上的独立复验：

```text
✔ state machine: legal path created -> preparing -> ready -> completed
✔ pricing: sold-out product is rejected with PRODUCT_UNAVAILABLE
✔ pricing: stale client total is rejected with STALE_CART
✔ web: idempotency — new, same, and 409 on same UUID + different body
ℹ tests 31 · pass 31 · fail 0 · duration 1182ms
```

#### 花絮三：Decryption failed 之谜

切换前最后的验收是行为矩阵测试——拿板子同款密钥加密发包打线上 Worker，结果全线 400 `Decryption failed`。三件套"明明对上了"，排查路径：

1. 先排除 IP 白名单——解密是 Worker 内存里的 AES 运算，全程无网络参与，白名单错的表现是"微信根本不推消息"，而不是"推过来了解不开"
2. `configured()` 检查通过说明四个 secrets 都存在；验签通过说明 Token 一致
3. 剩下唯一的自由度就是 EncodingAESKey 的值与 Worker 端解密实现

密钥本身先被洗清了嫌疑：板上密钥和公众号后台密钥的 SHA-256 逐字节一致，线上 Worker 的密钥哈希也一样（临时端点实测），同一份密文板子自己的 Node 脚本能解开、本地回环也能解开——密文没问题，密钥没问题，剩下的只能是**实现**。

决定性实验是往 Worker 里临时挂了一个调试端点，直接在 workerd 里调 `crypto.createDecipheriv`，回来的是一行干脆的报错：

```text
Error: [unenv] crypto.createDecipheriv is not implemented yet!
```

也就是说：**workerd 的 `node:crypto` 根本没有实现 `createDecipheriv`**。`wrangler.toml` 里写了 `nodejs_compat`，代码在 Node 里跑得好好的，104 个单元测试全绿——但那 104 个测试全跑在 Node 里，没有一个跑在 workerd 里，所以没有一个能抓到它。`nodejs_compat` 只承诺"这个名字存在"，不承诺"这个函数真的能用"。

修复是把 AES-256 整个用纯 TypeScript 重写了一遍（FIPS 197 官方测试向量 `8ea2b7ca516745bfeafc49904b496089` 过关，CBC + 全部 32 字节填充长度回环通过），加密/解密走手写实现，随机前缀走 WebCrypto 的 `getRandomValues`——`createHash("sha1")` 和 `timingSafeEqual` 倒是真的能在 workerd 里跑，留着不动。两个临时调试端点随修复一起删掉。提交 `daead5e`，104 个测试依旧全绿。

修复后的第一次线上矩阵测试回了一个 403 `AppID mismatch`——解密通了，403 只是因为模拟包里的 AppID 是占位符。真正的验收是当天 19:53，店主在手机上给公众号发了两个字"菜单"，回包准时到达："菜单和点单都在这里：https://dac.liuyc.uk/order"。数据库里 `wx_messages` 多了一行，`answers`/`ai_tasks` 都是 0——短指令本就不该进 AI 队列。**M5 正式完成**，Worker 从此是公众号的正式后端，板子退居回滚位。

这次的经验写进了排查手册：遇到 `Decryption failed`，先做决定性实验区分"密钥不一致"和"实现不一致"——前者换值即好，后者要读实现；以及一条更狠的：**永远不要只凭 `nodejs_compat` 就假定某个 Node API 在 workerd 里真的存在——上线前要在 workerd 里实测一次，Node 里的单元测试抓不到这类问题**。

#### 退役与交接

切换当天：公众号后台换 URL，微信验真一次过。旧链路按计划退役——板上 node 进程停止、端口释放、整个工作目录打了个 10KB 的归档包封存（含完整回滚配方），tunnel 的 systemd 服务交还管理员。最后做了一遍"拔管验证"：

```text
点单站:   http=200 (0.93s)
菜单 API: http=200（9 款在售）
微信验签: echostr 正常回显
```

板子从此只剩两个角色：开发环境，和重任务算力（图片生产、周报构建）——而且接法是纯出站轮询，连宕机都只是"重任务延迟"。

#### 验收表

| 检查项 | 命令 | 结果 |
|---|---|---|
| 单元测试 | `npm test` | 31/31 通过（1182ms） |
| schema 建表 | `sqlite3 :memory: < migrations/0001_schema.sql` | 16 表 + 29 索引 |
| 品牌防泄漏 | `bash scripts/check-no-dac-leak.sh` | `OK: no shop identity in core/ or adapters/` |
| 微信验签 | 带签名 GET `/wechat` | echostr 回显 |
| 错误签名 | 无签名 GET `/wechat` | 403 |
| 加密回环 | 矩阵测试：加密发包→解密→回包验证 | PASS |
| 断板验证 | 停板后访问点单站 / 菜单 API | 200（0.93s），无感知 |
| 仓库安全 | 三层敏感信息扫描 | 无泄漏（补 `.gitignore` 后） |

#### 复盘清单（给后来者）

1. **微信的失败是静默的**：加解密这类双向协议，"收到且处理"不等于"对方成功解析"，行为矩阵测试是唯一可靠的网
2. **选域名先验解析**：免费域名的"父域委派 + 深层 referral"是重灾区，一条 DoH 查询十秒钟避免一次域名迁移
3. **`.gitignore` 先于第一个 secret**：仓库初始化当天就该有，而不是泄漏之后
4. **占位取（链接模式）是弱权限账号的万能钥匙**：不碰 access_token 就不碰 IP 白名单，自托管场景少一个死结
5. **让单点退出而不是让单点更可靠**：板子越修越稳也是单点；把用户可见功能搬上边缘，故障从"崩溃"降级成"降级"
6. **密钥生效要等几分钟，别被 200 骗了**：Cloudflare 的 secret 写入返回 200 只是"收到了"，真正生效要 3–5 分钟 rollout；改完密钥先等一等再测，行为验证为准，不要只看接口返回值

***

#### 尾声：切流之后，店面继续长

公众号切到边缘只是上半场。切流的当晚，店面（`/`)和点单页（`/order`)又连着改了好几轮，全是店主在手机上真机验出来的：

- **先付后做**：下单先确认支付才进制作，取消与支付的竞态用服务端状态机兜住；商品图上了 R2，温度选项按饮品合并（热饮默认热，气泡冰美式只留冰，Dirty 只有标准冰）
- **单屏店面**：首页改成清华经管官网那种单屏大图 + 介绍，左上 logo 与店名，右上团队介绍、菜单两个按钮点按切换，不再往下滚；点单功能从首页拿掉，只留 `/order`
- **双语**：中英切换，9 款饮品的描述、标签、徽章全有英文（为此给 products 表加了三个字段）；团队页 11 个人，店主一个条目挂三个职务（董事长 · 咖啡师 · 开发者），Muse 也挂上了开发者，名字还是个链接，带着店主的邀请码
- **细节**：手机与桌面自适应、按钮间距、首页文案从"启迪第一深情咖啡馆"改回"第一深情咖啡厅"——地址还是启迪科技大厦 16 楼，那是位置，不是店名

到写这篇后记时，单元测试从 31 个长到了 117 个，店开着，限流 3/3。板子彻底退居幕后，只剩开发环境和重任务算力。

***

#### Reference:

- 仓库：[marktube/dac-shop](https://github.com/marktube/dac-shop)（Apache-2.0）
- 微信消息加解密官方文档（安全模式 / EncodingAESKey 规范）
- Cloudflare Workers Builds 与 D1 / Queues 文档
- 参考部署：第一深情咖啡厅 · Deepest Affection Café（DAC）

__免责声明：本项目与微信、Cloudflare 无任何隶属关系；文中所有密钥均为占位符，真实凭据不入仓库、不入日志。__

#### 落款：

本文记录由Deepseek Harnessss with GLM-5.3-Flash完成，迁移由 Muse（AI 助手，店内职务：董秘 · 开发者）全程代跑——调研、方案评审、代码实现、测试与线上验证；架构决策、密钥保管、域名与最终拍板由店主刘彦超本人完成。分工的边界很干净：AI 负责把"一个人开店"里可自动化的部分全部自动化，剩下的部分恰好是喝咖啡。

*刘彦超、Muse、Deepseek Harnessss with GLM-5.3-Flash 2026-12-02 · 于边缘节点上写就*

{% endraw %}
