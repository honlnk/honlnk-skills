# linkseek 使用实验记录（findings）

> 本文件是技能第八节的配套记录。Agent 实验后按模板追加；「已确认」级发现经用户同意后并入 SKILL.md 正文，细节仍留在这里。
> 引擎行为会漂移：超过约 3 个月未复现的结论标记「已失效」。

## 记录模板

```markdown
## YYYY-MM-DD <一句话结论>
- 状态：候选 / 已确认 / 已失效
- 场景：<什么类型的查询/任务>
- 标准方法：<按 SKILL.md 的做法> → 结果：<空 / N 条 / 跑偏到什么>
- 新方法：<具体参数与查询写法> → 结果：<N 条，切题情况>
- 结论：<这个方法什么时候用；如果是引擎侧问题，写明现象>
```

## 基线数据（2026-09-28，来自历史使用记录分析）

技能创建时的已知事实，供未来实验对照：

- `web_search` 空结果率约 21%（543 次调用中 121 次空）；按月趋势 7 月 16% → 8 月 29% → 9 月 24%
- 显式传 `language=zh-CN` 空率 32%，`language=en` 为 8%，不传约 23% → 已据此在技能中规定默认不传
- 空结果后同 query 原样重发 100% 仍空；改写 query 措辞约 50% 可救回
- 抓取类工具（web_fetch / web_fetch_render）失败率 <1%，非常稳定
- searx.space 公开实例实测（2026-09）：bing 错误率 0%、google 17%、ddg 61%、brave 73%、startpage/qwant 81-95%、baidu 98.5%（海外出口视角）——降级重试链选 bing,google 作为最后一档即依据于此
- 服务端 2026-09-28 起新增：空结果自动降级重试 + 诊断回传（部署前旧格式无诊断）
- 服务端 2026-09-29 起新增：异步任务系统——四个慢工具 `defer=true` 脱手、纯异步 `web_research`（fast/standard/deep 三档）、`get_result` 共用取结果（结果保留 60 分钟，重启丢失）；全链路移除 LLM 输出 token 上限（原全局 2000 截断），LLM 超时放宽为 10 分钟总闸。**注意：部署前的服务端没有这些参数/工具**

## 2026-10-26 SearXNG 中文短查询返回"非空但完全跑偏"的结果，切 cloud 直接提质
- 状态：候选
- 场景：查国产手机型号（"V2361A 参数"、"vivo S20 型号 V2361"），general 分类
- 标准方法：`web_search`（auto/SearXNG）→ 结果：非空但 100% 不相关（DeepSeek 官网、豆包新闻等无关域名），两次复现；这类"质量型失败"不触发空结果诊断，容易被误当成"网上没这信息"
- 新方法：`web_search provider='cloud'`（英文技术查询）→ 结果：10 条全部切题（Google 官方文档 + GitHub issue 原文）
- 结论：SearXNG 对部分中文短查询存在"有结果但不相关"的质量型失败，符合第六节场景 2 的切 cloud 时机。注意两次对比的查询语言不同（中/英），未做同语言严格对照；后续如再复现可升级「已确认」

## 2026-11-06 默认路径反转为云端优先——第四节/第六节 SOP 相应改写
- 状态：已确认（用户拍板，随服务端改造同批生效）
- 场景：全部搜索调用
- 标准方法：此前 AI 需判断何时手动传 `provider='cloud'`（14 天内手动 90 次，占搜索 36.7%）
- 新方法：服务端默认云端优先（Devin→Exa→DeepSeek→Brave 列表序），未命中自动回退本地；`provider` 参数保留但与默认一致
- 结论：常规搜索不再需要任何 provider 干预；唯一切本地的信号是显式传 `engines`。旧 findings（如 2026-10-26 中文短查询跑偏切 cloud）的 SOP 已并入默认行为，无需再手动切

## 2026-11-22 B 站结果实际带文字简介；web_search_answer 可传 engines="bilibili"
- 状态：已确认（当日实测，用户同意并入正文）
- 场景：搜 B 站视频（查询 `deepseek harness`，engines="bilibili"）
- 标准方法：SKILL.md 第六节原表述「B 站结果没有文字摘要，标题 + 作者/发布时间是主要判断依据」→ 结果：与实际不符，10 条结果中 8 条视频带简介文字（视频描述）
- 新方法：`web_search_answer(query, engines="bilibili", prompt=..., fetchCount=2)` → 结果：正常返回综合回答；抓取的视频页除简介全文外还解析出相关推荐视频列表（带 UP 主）。两个工具的抓取链路（src/fetch/fetch-source.ts）均内置 SPA/WAF 自动降级浏览器渲染
- 结论：第六节已改为四入口并修正摘要描述。另注：`web_research` 不支持定向 B 站——无 engines 参数，内部查询改写的 categories 白名单仅 general/it/science/news（src/research/pipeline.ts）
