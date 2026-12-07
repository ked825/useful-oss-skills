# 开源 Skill / 工具精选（useful-oss-skills）

> 由「开源Skill猎手」维护的精选清单，面向跨境电商运营、自动化与 AI 助理场景。

## 简介

本仓库汇总**活跃维护、文档相对清楚、可复用**的开源项目与 AI Agent Skill（含工具、框架、MCP/连接器、工作流模板）。

**筛选标准（摘要）**

- 近一年仍有推送（优先 2025 年后活跃）
- 文档/说明可读，星标与社区采用有一定参考价值（小众但强相关的跨境工具也会收录）
- 可复用：Skill 包、MCP、自动化框架、电商 SDK、内容流水线等
- **不编造**星标与描述；数据来自 GitHub 公开检索（抓取日见文末）

**更新节奏**

- 每周一约 09:00（Asia/Shanghai）例行更新
- 用户说「更新开源清单」时可立刻刷新

**第一版条目数**：25 · **当前条目数**：65（🆕 = 本周新增）

## 目录

- [AI Agent / Skills](#AI-Agent-Skills)
- [MCP 与连接器](#MCP-与连接器)
- [自动化与爬虫](#自动化与爬虫)
- [电商与运营](#电商与运营)
- [内容与图片](#内容与图片)
- [通用效率](#通用效率)
- [线下门店](#线下门店)

## AI Agent / Skills

### [anthropics/skills](https://github.com/anthropics/skills)

- **一句话**：Anthropic 官方 Agent Skills 公开仓库，可复用的技能包与规范参考。
- **适合场景**：给 Claude / 兼容 Agent 装官方技能，做二次开发与规范对齐
- **星标**：186,964
- **近况**：最近推送约 2026-10-28（GitHub `pushed_at` UTC 日期）

### [obra/superpowers](https://github.com/obra/superpowers)

- **一句话**：面向编程 Agent 的技能框架与软件开发方法论，社区采用极广。
- **适合场景**：统一 Claude Code / Cursor 等编码 Agent 的工作流与技能体系
- **星标**：311,545
- **近况**：最近推送约 2026-11-03（GitHub `pushed_at` UTC 日期）

### [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)

- **一句话**：收录 2800+ 可复用 AI Agent Skills，覆盖 Claude Code、Codex、Cursor、Gemini CLI。
- **适合场景**：快速检索现成技能包，扩展客服、运营、开发助手能力
- **星标**：49,079
- **近况**：最近推送约 2026-11-03（GitHub `pushed_at` UTC 日期）

### [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills)

- **一句话**：面向 Claude Code 等 Agent 的营销技能包：CRO、文案、SEO、数据分析与增长。
- **适合场景**：独立站/店铺落地页优化、广告与 SEO 文案、增长实验
- **星标**：60,581
- **近况**：最近推送 2026-11-12（Asia/Shanghai，来自 GitHub `pushed_at` 2026-11-11T17:49:23Z）

### [boringmarketer/boring-marketing-skills](https://github.com/boringmarketer/boring-marketing-skills)

- **一句话**：32 个免费营销 Agent 技能（调研、定位、文案、落地页、SEO/AI 搜索、广告、邮件与内容，另含本地商家包），无需付费工具，MIT。
- **适合场景**：独立站/店铺的获客与内容营销、SEO 与广告素材；可用 `npx skills add` 安装
- **星标**：796
- **近况**：最近推送 2026-11-18（Asia/Shanghai，来自 GitHub `pushed_at` 2026-11-17T22:53:58Z）


### [UnderleveledBuilder/awesome-social-media-skills](https://github.com/UnderleveledBuilder/awesome-social-media-skills)

- **一句话**：自媒体运营 Agent Skill 精选目录，覆盖小红书、抖音、公众号、视频号、B 站、X、YouTube、TikTok、LinkedIn 的选题、写稿、配图、发布与数据。
- **适合场景**：按平台检索可复用的内容运营技能包，给 Claude Code / Codex / 豆包等智能体扩充自媒体能力（CC0）
- **星标**：346
- **近况**：最近推送 2026-11-24（Asia/Shanghai，来自 GitHub `pushed_at` 2026-11-23T17:18:56Z）

### [mankidev/antialgorithm](https://github.com/mankidev/antialgorithm)

- **一句话**：创意向 Agent Skill：先让模型写出最平均的第一选择，再按项目理由刻意偏离，用于命名、点子、海报与界面。
- **适合场景**：店铺视觉、海报、品牌命名与落地页，想避开千篇一律的 AI 风格时；可用 `npx skills add` 安装（MIT）
- **星标**：1,015
- **近况**：最近推送 2026-11-26（Asia/Shanghai，来自 GitHub `pushed_at` 2026-11-26T08:55:26Z）

## MCP 与连接器

### [punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers)

- **一句话**：社区主流 MCP Server 精选目录，按场景与语言分类齐全。
- **适合场景**：挑选浏览器、数据库、电商、办公类 MCP 插件
- **星标**：97,239
- **近况**：最近推送约 2026-11-02（GitHub `pushed_at` UTC 日期）

### [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers)

- **一句话**：Model Context Protocol 官方参考服务器集合。
- **适合场景**：学习标准 MCP 实现，对接文件系统、Git、浏览器等基础能力
- **星标**：91,765
- **近况**：最近推送约 2026-10-29（GitHub `pushed_at` UTC 日期）

### [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp)

- **一句话**：微软官方 Playwright MCP Server，让 Agent 操控浏览器。
- **适合场景**：在 Claude / Cursor 里驱动网页操作、测试与抓取
- **星标**：39,118
- **近况**：最近推送约 2026-11-01（GitHub `pushed_at` UTC 日期）

### [firecrawl/firecrawl-mcp-server](https://github.com/firecrawl/firecrawl-mcp-server)

- **一句话**：Firecrawl 官方 MCP：搜索、抓取、结构化网页上下文给 Agent。
- **适合场景**：竞品调研、商品页解析、知识库采集接入 Agent
- **星标**：7,755
- **近况**：最近推送约 2026-11-03（GitHub `pushed_at` UTC 日期）

### [GeLi2001/shopify-mcp](https://github.com/GeLi2001/shopify-mcp)

- **一句话**：Shopify API 的 MCP Server，可在 Claude / Cursor 中调用店铺能力。
- **适合场景**：Shopify 店铺商品、订单相关操作的 Agent 化
- **星标**：239
- **近况**：最近推送约 2026-04-05（GitHub `pushed_at` UTC 日期）

### [amzn/selling-partner-agentic-toolkit](https://github.com/amzn/selling-partner-agentic-toolkit)

- **一句话**：Amazon 官方 Selling Partner 连接器（MCP）配套技能：销售分析、断货预警、FBA 入仓、Listing 排障、月结对账；写操作均需人工确认。
- **适合场景**：亚马逊卖家用 AI 助理查数据、做补货与 FBA 计划（需 Seller Central OAuth 授权）
- **星标**：39
- **近况**：最近推送 2026-11-12（Asia/Shanghai，来自 GitHub `pushed_at` 2026-11-11T21:22:57Z）

### [YosefHayim/ebay-mcp](https://github.com/YosefHayim/ebay-mcp)

- **一句话**：本地 MCP Server，把 AI 助理接到 eBay 卖家 API（Listing、订单、营销，支持 OAuth）。
- **适合场景**：eBay 跨境店铺的商品上架、订单查询与营销自动化
- **星标**：201
- **近况**：最近推送 2026-11-15（Asia/Shanghai，来自 GitHub `pushed_at` 2026-11-15T14:30:43Z）


### 🆕 [meka-im/google-trends-for-agent](https://github.com/meka-im/google-trends-for-agent)

- **一句话**：开源 Google Trends 替代方案（MIT）：给 Agent 用的 CLI 与本地 MCP，用 59 个 Google Ads 锚点校准每日搜索量。
- **适合场景**：选品和 SEO 时看关键词趋势与搜索量；可用 `npx -y -p google-trends-for-agent gtfa`，或把 `gtfa-mcp` 加到 Claude Code / Cursor（需 Node.js 20+）
- **星标**：317
- **近况**：最近推送 2026-12-05（Asia/Shanghai，来自 GitHub `pushed_at` 2026-12-05T12:59:55Z）

## 自动化与爬虫

### [browser-use/browser-use](https://github.com/browser-use/browser-use)

- **一句话**：开源 AI 浏览器 Agent 库，支持本地与云端隐身浏览器。
- **适合场景**：卖家后台自动化、多站点流程、登录态网页任务
- **星标**：119,918
- **近况**：最近推送约 2026-11-02（GitHub `pushed_at` UTC 日期）

### [Skyvern-AI/skyvern](https://github.com/Skyvern-AI/skyvern)

- **一句话**：用视觉 + LLM 自动化浏览器工作流的开源 RPA。
- **适合场景**：页面结构常变的后台操作、表单填写、跨站流程
- **星标**：23,336
- **近况**：最近推送约 2026-11-03（GitHub `pushed_at` UTC 日期）

### [microsoft/playwright](https://github.com/microsoft/playwright)

- **一句话**：跨浏览器 Web 自动化与测试框架，生态完善。
- **适合场景**：稳定脚本化店铺操作、E2E 测试、页面抓取底座
- **星标**：99,171
- **近况**：最近推送约 2026-11-03（GitHub `pushed_at` UTC 日期）

### [n8n-io/n8n](https://github.com/n8n-io/n8n)

- **一句话**：可自托管的工作流自动化平台，原生支持 AI 节点。
- **适合场景**：订单通知、库存同步、客服工单、定时运营流水线
- **星标**：209,432
- **近况**：最近推送约 2026-11-03（GitHub `pushed_at` UTC 日期）

### [enescingoz/awesome-n8n-templates](https://github.com/enescingoz/awesome-n8n-templates)

- **一句话**：280+ 免费 n8n 模板，覆盖 Gmail、表格、消息与常见 SaaS。
- **适合场景**：快速复用现成运营与办公自动化流程
- **星标**：26,244
- **近况**：最近推送约 2026-09-12（GitHub `pushed_at` UTC 日期）

### [unclecode/crawl4ai](https://github.com/unclecode/crawl4ai)

- **一句话**：面向 LLM 的开源爬虫，把网页转成干净 Markdown。
- **适合场景**：竞品页、政策页、商品详情采集后喂给 Agent / RAG
- **星标**：86,822
- **近况**：最近推送约 2026-11-03（GitHub `pushed_at` UTC 日期）

### [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)

- **一句话**：为 AI Agent 设计的网页数据 API / 爬取库。
- **适合场景**：大规模站点抓取、搜索增强、结构化数据抽取
- **星标**：198,164
- **近况**：最近推送约 2026-11-03（GitHub `pushed_at` UTC 日期）

### [activepieces/activepieces](https://github.com/activepieces/activepieces)

- **一句话**：开源 AI 工作流自动化平台（类 Zapier/n8n），内置约 400 个 MCP Server 与 AI Agent 节点。
- **适合场景**：无代码串联店铺、表格、消息与 AI 步骤；可自托管
- **星标**：25,546
- **近况**：最近推送 2026-11-16（Asia/Shanghai，来自 GitHub `pushed_at` 2026-11-15T23:15:15Z）

## 电商与运营

### [medusajs/medusa](https://github.com/medusajs/medusa)

- **一句话**：面向开发者与 Agent 的灵活开源电商平台。
- **适合场景**：自建独立站 / headless 商城、订单与目录 API
- **星标**：37,069
- **近况**：最近推送约 2026-11-03（GitHub `pushed_at` UTC 日期）

### [easycb/easycb-go](https://github.com/easycb/easycb-go)

- **一句话**：Go 语言跨境卖家开放平台 SDK：TikTok Shop、Shopee、Lazada、SHEIN、Ozon 等。
- **适合场景**：多平台订单/商品接口对接、跨境卖家工具后端
- **星标**：173
- **近况**：最近推送约 2026-08-24（GitHub `pushed_at` UTC 日期）

### [Shopify/shopify_python_api](https://github.com/Shopify/shopify_python_api)

- **一句话**：Shopify 官方 Python Admin API 客户端库。
- **适合场景**：用 Python 管理 Shopify 商品、订单与应用集成
- **星标**：1,430
- **近况**：最近推送约 2026-08-25（GitHub `pushed_at` UTC 日期）

### [BetaStreetOmnis/xhs_ai_publisher](https://github.com/BetaStreetOmnis/xhs_ai_publisher)

- **一句话**：小红书 AI 内容创作与发布工具（桌面端 + FastAPI + 浏览器自动化）。
- **适合场景**：种草内容生成、预览发布、社媒引流获客
- **星标**：2,095
- **近况**：最近推送约 2026-11-03（GitHub `pushed_at` UTC 日期）

### [nexscope-ai/eCommerce-Skills](https://github.com/nexscope-ai/eCommerce-Skills)

- **一句话**：跨平台电商 Agent 技能集（Amazon、Shopify、eBay、Etsy、TikTok Shop、Walmart）：选品、营销自动化、供应链与经营分析。
- **适合场景**：跨境多平台卖家的选品调研、增长策略与运营分析；`npx skills add` 安装
- **星标**：1,422
- **近况**：最近推送 2026-11-11（Asia/Shanghai，来自 GitHub `pushed_at` 2026-11-11T03:42:39Z）

### [nexscope-ai/Amazon-Skills](https://github.com/nexscope-ai/Amazon-Skills)

- **一句话**：52 个面向亚马逊卖家的免费 Agent 技能：关键词研究、Listing 优化、FBA 费用计算、PPC 广告等。
- **适合场景**：亚马逊 Listing 撰写/审计、关键词与竞品分析、广告优化
- **星标**：870
- **近况**：最近推送 2026-11-11（Asia/Shanghai，来自 GitHub `pushed_at` 2026-11-11T03:42:47Z）

### [congminh1254/shopee-sdk](https://github.com/congminh1254/shopee-sdk)

- **一句话**：轻量 TypeScript SDK，对接 Shopee Open API v2：自动签名、可插拔 Token 存储，文档称覆盖全部端点。
- **适合场景**：Shopee 东南亚店铺的订单、商品等接口对接与卖家工具后端
- **星标**：239
- **近况**：最近推送 2026-11-18（Asia/Shanghai，来自 GitHub `pushed_at` 2026-11-17T17:08:48Z）

### [40RTY-ai/shopify-admin-skills](https://github.com/40RTY-ai/shopify-admin-skills)

- **一句话**：社区维护的 Shopify 店铺运营 Agent 技能：116 个技能覆盖 11 类，另有 21 个定时例程盯库存、履约、财务与客户健康。
- **适合场景**：用 Claude Code / Cursor 等助手做 Shopify 日常运营、报表与异常巡检
- **星标**：205
- **近况**：最近推送 2026-10-27（Asia/Shanghai，来自 GitHub `pushed_at` 2026-10-26T16:43:21Z）

### [Weaverse/shopify-hydrogen-skills](https://github.com/Weaverse/shopify-hydrogen-skills)

- **一句话**：面向 Shopify Hydrogen 店面开发、维护与升级的 Agent 技能，适配 Claude Code、Cursor、Copilot 等（对齐 Hydrogen 2026.10）。
- **适合场景**：用 AI 助理搭建或改版 Hydrogen 独立站、做版本升级
- **星标**：98
- **近况**：最近推送 2026-11-21（Asia/Shanghai，来自 GitHub `pushed_at` 2026-11-21T06:05:15Z）

### [chattermate/chattermate.chat](https://github.com/chattermate/chattermate.chat)

- **一句话**：可自托管的开源 AI 客服（支持人工接管），打通网页、WhatsApp、Instagram、Messenger、Slack、邮件，并支持 MCP 与自带模型。
- **适合场景**：店铺/独立站客服自动化、多渠道收件箱、知识库问答（Apache-2.0）
- **星标**：176
- **近况**：最近推送 2026-11-22（Asia/Shanghai，来自 GitHub `pushed_at` 2026-11-22T02:31:46Z）

### [noique/cross-border-ecommerce-skills](https://github.com/noique/cross-border-ecommerce-skills)

- **一句话**：58 个跨境电商/DTC Agent 技能（中英），覆盖选品、Listing、广告、财务、红人与 VOC；事实标注来源并设证据闸，避免编造数据。
- **适合场景**：品牌出海与亚马逊/独立站运营辅助；数据不足时会明确提示，而不是编数字
- **星标**：103
- **近况**：最近推送 2026-08-02（Asia/Shanghai，来自 GitHub `pushed_at` 2026-08-01T20:16:06Z）


### [zarockfat/zgg-find-ecommerce-skills](https://github.com/zarockfat/zgg-find-ecommerce-skills)

- **一句话**：电商 AI Skill 导航：按平台与需求检索开源技能，收录约 245 个技能、覆盖 Amazon、TikTok Shop、Shopee、Shopify 等 28 个平台，并带本地可视化网页。
- **适合场景**：选品、文案、主图、达人、广告等不知道该装哪个技能时，先查找并核对费用与安装条件（MIT）
- **星标**：195
- **近况**：最近推送 2026-11-21（Asia/Shanghai，来自 GitHub `pushed_at` 2026-11-20T18:47:45Z）


### 🆕 [xjli360/sealeap-ecommerce-skills](https://github.com/xjli360/sealeap-ecommerce-skills)

- **一句话**：198 个 MIT 许可的电商 Agent Skill，覆盖 Shopify、Etsy、eBay、TikTok Shop、Walmart、Mercado Libre、OZON、Wayfair 的选品、商品、内容、履约与广告工作流。
- **适合场景**：多平台运营任务（复制单个 Skill 文件夹即可，不必装全套）；OZON 模块需自行准备 MPstats 数据。与清单中的 Nexscope eCommerce-Skills 互补，并补充拉美、俄罗斯等平台
- **星标**：198
- **近况**：最近推送 2026-12-06（Asia/Shanghai，来自 GitHub `pushed_at` 2026-12-06T04:23:41Z）

### 🆕 [liangdabiao/amazon-sorftime-research-MCP-skill](https://github.com/liangdabiao/amazon-sorftime-research-MCP-skill)

- **一句话**：亚马逊选品与竞品分析技能集：Listing 穿透、品类选品、关键词、评论痛点，并可对接 Sorftime、Sif、西柚、卖家精灵等数据 MCP。
- **适合场景**：亚马逊调研、Listing 打造与 1688 寻源编排；完整数据能力通常需要上述第三方 MCP 的账号或 Key。GitHub 未标注许可证
- **星标**：1,398
- **近况**：最近推送 2026-11-30（Asia/Shanghai，来自 GitHub `pushed_at` 2026-11-30T00:51:10Z）

### 🆕 [Boom-Vitt/claude-thai-business-skills](https://github.com/Boom-Vitt/claude-thai-business-skills)

- **一句话**：面向泰国 SME 的 12 个 Claude Code 商业咨询 Skill：分渠道定价（含 Shopee Mall / Lazada / TikTok Shop）、进口落地成本、KOL 预扣税、90 天现金流和渠道组合。
- **适合场景**：泰国站定价与利润测算、1688/Alibaba 进口落地成本（含 VAT 7% 与 FDA/TISI 提示）、达人合作税务；可用 `/plugin marketplace add Boom-Vitt/claude-thai-business-skills` 安装（MIT）。星标不多，但与泰国跨境经营强相关
- **星标**：22
- **近况**：最近推送 2026-10-22（Asia/Shanghai，来自 GitHub `pushed_at` 2026-10-22T13:06:29Z）

## 内容与图片

### [Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI)

- **一句话**：模块化扩散模型 GUI / API，本地图像与工作流生产主力。
- **适合场景**：商品主图、详情图、广告素材批量生成与节点工作流
- **星标**：144,787
- **近况**：最近推送约 2026-11-03（GitHub `pushed_at` UTC 日期）

### [PaddlePaddle/PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR)

- **一句话**：强大 OCR / 文档结构化工具，把图片与 PDF 变成可用数据。
- **适合场景**：发票、面单、包装图、竞品截图文字提取
- **星标**：92,190
- **近况**：最近推送约 2026-09-16（GitHub `pushed_at` UTC 日期）

### [blader/humanizer](https://github.com/blader/humanizer)

- **一句话**：Agent Skill：去除 AI 写作痕迹，让文案更自然。
- **适合场景**：Listing、社媒文案、客服话术润色去 AI 感
- **星标**：64,203
- **近况**：最近推送约 2026-10-28（GitHub `pushed_at` UTC 日期）

### [feichanggege/ecommerce-visual-copywriting-skill](https://github.com/feichanggege/ecommerce-visual-copywriting-skill)

- **一句话**：中文电商视觉策划 Skill：主图/详情页/A+ 的图内文案、生图 Prompt 与合规审查，先建证据账本再出执行卡。
- **适合场景**：商品主图与详情页策划、AI 生图提示词、图文合规自查
- **星标**：1,100
- **近况**：最近推送 2026-10-30（Asia/Shanghai，来自 GitHub `pushed_at` 2026-10-30T03:59:53Z）

### [1038lab/ComfyUI-RMBG](https://github.com/1038lab/ComfyUI-RMBG)

- **一句话**：ComfyUI 自定义节点：高质量抠图去背景，并支持物体、人脸、服装等分割。
- **适合场景**：商品图批量去背景、白底图与换背景流水线（GPL-3.0）
- **星标**：2,234
- **近况**：最近推送 2026-10-20（Asia/Shanghai，来自 GitHub `pushed_at` 2026-10-20T08:31:47Z）

### [xixihhhh/clipforge](https://github.com/xixihhhh/clipforge)

- **一句话**：开源 AI 带货短视频工具（原「带货剪手」）：一张商品图自动提炼卖点、写种草脚本、锁定原图不变形并配音字幕，可发多平台。
- **适合场景**：抖音小店/快手/小红书/TikTok Shop 卖货短视频批量出片；可本地自部署（AGPL-3.0）
- **星标**：1,380
- **近况**：最近推送 2026-11-21（Asia/Shanghai，来自 GitHub `pushed_at` 2026-11-20T16:48:48Z）

### [diego3g/craft](https://github.com/diego3g/craft)

- **一句话**：面向 AI Agent 的设计技能：先写设计简报，再按设计系统产出含各种状态的界面并做评审，支持 Figma 或 HTML。
- **适合场景**：独立站/落地页与后台界面的设计稿、状态补全与设计走查
- **星标**：419
- **近况**：最近推送 2026-11-22（Asia/Shanghai，来自 GitHub `pushed_at` 2026-11-21T21:19:25Z）


### [threerocks/article2media](https://github.com/threerocks/article2media)

- **一句话**：把一篇文章或一条视频（抖音 / B 站 / YouTube 可先转逐字稿）做成小红书图文、杂志长图、公众号排版和本地 AI 配音口播短视频的开源 Skill，带自动验收。
- **适合场景**：内容二次分发、种草图文与口播短视频；需 Node.js 22 与 Chrome，MIT，零 npm 依赖
- **星标**：597
- **近况**：最近推送 2026-11-23（Asia/Shanghai，来自 GitHub `pushed_at` 2026-11-23T05:33:49Z）

### [CzzzzzzJ/mdldm-maitian](https://github.com/CzzzzzzJ/mdldm-maitian)

- **一句话**：开源自媒体发布工作台：一期内容分发到 B 站 / 抖音 / 小红书 / 视频号 / YouTube / X 等，含数据大屏与飞书通知；用本机已登录浏览器操作，不保存平台密码。
- **适合场景**：多平台内容分发与播放/粉丝数据监控；国内平台通常只填写不代发布，需本机常开的 Mac/Windows（MIT）
- **星标**：2,448
- **近况**：最近推送 2026-11-28（Asia/Shanghai，来自 GitHub `pushed_at` 2026-11-28T15:19:47Z）

### [omnimux-ai/omnimux-client](https://github.com/omnimux-ai/omnimux-client)

- **一句话**：开源本地 AI 电商带货与 UGC 短视频工作台（macOS/Windows），含数字人资产库、多模态画布与多轨剪辑，可与 Agent 协同编辑。
- **适合场景**：商品广告片、UGC 带货短视频本地制作；AGPL-3.0 可自用，对外商用分发可能需商业许可，模型可用官方通道或自带 API Key
- **星标**：153
- **近况**：最近推送 2026-11-29（Asia/Shanghai，来自 GitHub `pushed_at` 2026-11-29T11:11:14Z）

### [blotato/contentskills](https://github.com/blotato/contentskills)

- **一句话**：面向 Agent 的内容技能包：写脚本、做/剪视频、百余种主题与特效，以及社媒发布与私信自动化；本地仪表盘审批分镜。
- **适合场景**：在 Claude Code / Cursor 等里做短视频与内容流水线；代码 AGPL-3.0，可选付费素材，社媒发布走 Blotato 服务
- **星标**：311
- **近况**：最近推送 2026-11-30（Asia/Shanghai，来自 GitHub `pushed_at` 2026-11-29T21:50:55Z）

### [oil-oil/oil-slide](https://github.com/oil-oil/oil-slide)

- **一句话**：给 Agent 用的演示文稿 Skill：先出整套设计稿，再生成可改字的 HTML 幻灯片或原生 PPTX，也支持 3:4 小红书图文。
- **适合场景**：课程/发布会 PPT、小红书轮播图；可用 `npx skills add` 安装，另有网页版 slide.oiloil.org（MIT）
- **星标**：124
- **近况**：最近推送 2026-11-29（Asia/Shanghai，来自 GitHub `pushed_at` 2026-11-29T13:17:47Z）


### 🆕 [liangdabiao/ecom-details-image](https://github.com/liangdabiao/ecom-details-image)

- **一句话**：面向 Claude Code / Codex / WorkBuddy 的电商视觉创作 Skill：输入产品图和需求，生成主图、详情页、社媒图与直播场景图的简报和提示词，也可直接出图。
- **适合场景**：跨境/国内商品主图与详情页整套视觉（含 Campaign Style Lock 统一配色与风格）；出图需即梦 dreamina-canvas CLI（Seedream 5.5）或 apiz CLI（GPT-Image-2），未装 CLI 时仍可只出 Prompt。GitHub 未标注许可证
- **星标**：2,019
- **近况**：最近推送 2026-11-27（Asia/Shanghai，来自 GitHub `pushed_at` 2026-11-27T00:15:10Z）

### 🆕 [xianyu110/ecommerce-image-skills](https://github.com/xianyu110/ecommerce-image-skills)

- **一句话**：12 个电商出图 Agent Skill，覆盖 Amazon 白底主图 / A+、场景图、模特图、小红书封面、淘宝详情页等，面向 GPT Image 2.5。
- **适合场景**：一张产品随手拍出多平台货架图；可用 `npx skills add xianyu110/ecommerce-image-skills` 安装（MIT），适配 Claude Code / Codex / Cursor
- **星标**：217
- **近况**：最近推送 2026-10-08（Asia/Shanghai，来自 GitHub `pushed_at` 2026-10-08T11:38:20Z）

### 🆕 [xianyu110/ecommerce-video-skills](https://github.com/xianyu110/ecommerce-video-skills)

- **一句话**：13 个电商短视频 Agent Skill：一张商品图即可在本地做成带配音、字幕和 BGM 的 9:16 带货视频，无需云端视频 API。
- **适合场景**：抖音 / TikTok Shop / 视频号 / 小红书短视频；本地 ffmpeg + edge-tts 渲染，可用 `npx skills add xianyu110/ecommerce-video-skills` 安装（MIT）。与清单中的 ClipForge 互补（本仓库是可拆开安装的技能包）
- **星标**：170
- **近况**：最近推送 2026-10-05（Asia/Shanghai，来自 GitHub `pushed_at` 2026-10-05T14:13:51Z）

### 🆕 [alchaincyf/huashu-douyin-kit](https://github.com/alchaincyf/huashu-douyin-kit)

- **一句话**：基于抖音开放 CLI 的 Agent Skill（抖音百宝箱）：拆爆款、对标账号、热点简报、作品复盘；2026-12-05 起官方 CLI 能力收缩后，改用已登录网页补位和视频理解。
- **适合场景**：分析抖音内容和账号、准备发布素材（发布会停在确认前）；需 douyin-open-cli 扫码登录，网页补位需浏览器能力，视频理解需火山方舟 API Key。不做批量刷评或自动营销（MIT）
- **星标**：138
- **近况**：最近推送 2026-12-05（Asia/Shanghai，来自 GitHub `pushed_at` 2026-12-05T08:59:50Z）

## 通用效率

### [langgenius/dify](https://github.com/langgenius/dify)

- **一句话**：开源 LLM 应用平台：Agent 工作流、RAG、工具编排。
- **适合场景**：自建客服 Agent、知识库问答、运营助手后台
- **星标**：160,317
- **近况**：最近推送约 2026-11-03（GitHub `pushed_at` UTC 日期）

### [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector)

- **一句话**：AI Agent Skill 安全扫描器，检测恶意与风险技能。
- **适合场景**：安装第三方 Skill / MCP 前做安全体检
- **星标**：24,105
- **近况**：最近推送约 2026-11-03（GitHub `pushed_at` UTC 日期）

### [googleworkspace/cli](https://github.com/googleworkspace/cli)

- **一句话**：Google Workspace CLI（Drive/Gmail/Calendar/Sheets 等），含 AI agent skills。
- **适合场景**：用命令行 / Agent 操作表格、邮件、日历做运营协作
- **星标**：32,079
- **近况**：最近推送约 2026-11-03（GitHub `pushed_at` UTC 日期）


## 线下门店

面向线下电器店等实体零售：进销存、收银 POS、客户与售后维修单、下单；优先中文可用、可接微信小程序。星标与推送时间来自 GitHub API（检索日 2026-11-11），推送日期已换算为 Asia/Shanghai。

### [jishenghua/jshERP](https://github.com/jishenghua/jshERP)

- **一句话**：国产开源进销存 ERP（管伊佳，原华夏 ERP），覆盖零售、采购、销售、仓库与财务，可商用。
- **适合场景**：电器店日常进销存、零售开单、采购入库、库存调拨与组装拆卸；不含专用维修工单，微信移动端主要在官方网络版。
- **上手难度**：中（需自建服务器，部署 Java 8 + MySQL + Redis + Nginx；有中文部署教程与打包文件）
- **许可证/限制**：Apache-2.0，开源可商用；官方另有网络版（约 198 元/年）与付费插件。
- **星标**：4,697
- **近况**：最近推送 2026-11-11（Asia/Shanghai，来自 GitHub `pushed_at` 2026-11-11T07:03:26Z）

### [fushengqian/fuint](https://github.com/fushengqian/fuint)

- **一句话**：面向实体店的会员营销 + POS 收银系统，支持微信小程序 / H5，打通线上下单与代客收银。
- **适合场景**：电器店前台收银、会员储值/积分/次卡、店员代客下单与小票打印；库存采购深度不如专职 ERP，也无专用维修工单。
- **上手难度**：中（需自建服务器，JDK 17 + MySQL + Redis；可用宝塔降低门槛；前端小程序在配套仓库）
- **许可证/限制**：AGPL-3.0；README 要求保留版权，商用需购买源码授权。
- **星标**：1,800
- **近况**：最近推送 2026-11-11（Asia/Shanghai，来自 GitHub `pushed_at` 2026-11-11T03:35:43Z）

### [gongfuxiang/shopxo](https://github.com/gongfuxiang/shopxo)

- **一句话**：企业级开源商城，支持微信等六端小程序、多门店与进销存（部分能力为应用商店插件）。
- **适合场景**：给电器店做微信小程序下单、多门店核销/代客下单；完整进销存、收银等能力多在应用商店，需单独确认是否免费。
- **上手难度**：中（需自建 PHP 服务器，基于 ThinkPHP 8；有安装与文档站点）
- **许可证/限制**：MIT，核心可商用、可二次开发；进销存 / 多门店 / 收银等扩展常见于官方应用商店，可能收费。
- **星标**：3,349
- **近况**：最近推送 2026-11-03（Asia/Shanghai，来自 GitHub `pushed_at` 2026-11-03T11:25:55Z）

### [crmeb/CRMEB](https://github.com/crmeb/CRMEB)

- **一句话**：文档较完善的开源微信小程序商城，覆盖下单、会员与营销，声明可免费商用。
- **适合场景**：顾客用微信小程序浏览电器并下单、会员与优惠券运营；偏线上商城，不是门店进销存或维修工单系统。
- **上手难度**：中偏低（需自建 PHP 服务器；提供 Docker / 宝塔文档，不支持普通虚拟主机）
- **许可证/限制**：Apache-2.0，开源版声明可免费商用、无隐藏功能限制；另有插件/主题市场，扩展可能收费。
- **星标**：9,467
- **近况**：最近推送 2026-10-28（Asia/Shanghai，来自 GitHub `pushed_at` 2026-10-28T07:28:48Z）

### [xmosnewone/ICEPOS-Cashier-System](https://github.com/xmosnewone/ICEPOS-Cashier-System)

- **一句话**：全代码开源的门店收银系统，支持离线、扫码枪、小票打印与微信/支付宝收款。
- **适合场景**：电器店柜台收银、多门店、库存校验与促销；移动端可适配小程序。社区较小，不是完整进销存或维修工单。
- **上手难度**：中偏低（收银端可装在单台 Windows 电脑，另需 PHP 7.2–7.4 + MySQL 后台；有官方安装文档与用户手册）
- **许可证/限制**：Apache-2.0，可商用，但须保留「佛山市顺德区方程软件开发工作室」版权标注。
- **星标**：110
- **近况**：最近推送 2026-06-11（Asia/Shanghai，来自 GitHub `pushed_at` 2026-06-11T13:59:01Z）

### [Dolibarr/dolibarr](https://github.com/Dolibarr/dolibarr)

- **一句话**：较轻量的开源 ERP/CRM，含库存、订单、POS 与干预/售后工单，支持多语言（含中文）。
- **适合场景**：想用一套系统管进销存、客户、收银台和上门/售后维修单的电器店；无官方微信小程序。
- **上手难度**：中（需自建 PHP + MySQL/MariaDB；Windows 可用 DoliWamp 一键包，也有 Docker）
- **许可证/限制**：GPL-3.0-or-later，可自用商用，改衍生作品需保持 GPL；部分第三方扩展可能收费。
- **星标**：7,850
- **近况**：最近推送 2026-11-11（Asia/Shanghai，来自 GitHub `pushed_at` 2026-11-11T12:45:50Z）

### [frappe/erpnext](https://github.com/frappe/erpnext)

- **一句话**：功能完整且全部开源的 ERP，含库存、POS、采购、客户支持与资产/序列号管理。
- **适合场景**：需要序列号/质保、库存与售后支持、收银台一体化的电器店；有社区中文翻译，无官方微信小程序。
- **上手难度**：高（需自建 Frappe 环境或 Docker，学习曲线陡，一般要技术人员实施）
- **许可证/限制**：GPL-3.0，模块全部开源可商用，衍生作品需保持 GPL；官方 Frappe Cloud 托管另行收费。
- **星标**：41,187
- **近况**：最近推送 2026-11-11（Asia/Shanghai，来自 GitHub `pushed_at` 2026-11-11T12:43:48Z）

### [odoo/odoo](https://github.com/odoo/odoo)

- **一句话**：生态最全的开源 ERP，社区版含库存、POS、CRM 与维修模块；高级功能多在付费企业版。
- **适合场景**：希望一套系统覆盖进销存、收银、客户和维修工单的电器店；有中文界面，微信需第三方应用。
- **上手难度**：高（需自建 Python + PostgreSQL，或使用官方付费云；模块多、实施复杂）
- **许可证/限制**：社区版 LGPLv3；会计本地化、部分高级 POS/现场服务等常见于付费 Enterprise。GitHub 许可证元数据为 Other。
- **星标**：55,709
- **近况**：最近推送 2026-11-11（Asia/Shanghai，来自 GitHub `pushed_at` 2026-11-11T12:11:41Z）

## 更新记录

### 2026-12-07

- 新增 8 条（标 🆕）：电商视觉 Skill（ecom-details-image）、12 个电商出图技能、13 个电商短视频技能、抖音百宝箱、SeaLeap 八平台电商技能、亚马逊 Sorftime/卖家精灵调研技能、泰国 SME 商业技能、Google Trends Agent MCP。
- 本批侧重：商品主图/详情与带货短视频技能包、TikTok Shop 等多平台运营技能、泰国站定价与落地成本，以及选品用的趋势/亚马逊调研工具。
- 数据来源：GitHub 搜索 + `repos` API + README 核对；星标与推送时间为 2026-12-07 快照。

### 2026-11-30

- 新增 8 条（标 🆕）：自媒体 Skill 精选目录、AntiAlgorithm 创意技能、张滚滚电商 Skill 导航、article2media 内容转分发、麦田多平台发布工作台、OmniMux 电商带货视频工作台、ContentSkills、Oil Slide 演示文稿/小红书图文。
- 本批侧重：自媒体与内容二次分发、电商带货短视频、电商技能导航，以及避开模板化 AI 视觉的创意技能。
- 数据来源：GitHub 搜索 + `repos` API + README 核对；星标与推送时间为 2026-11-30 快照。

### 2026-11-23

- 新增 8 条（标 🆕）：Boring Marketing Skills、Shopee TypeScript SDK、Shopify Admin Skills、Shopify Hydrogen Skills、Chattermate 开源客服、跨境电商 Skills（noique）、ClipForge 带货短视频、Craft 设计技能。
- 本批侧重：Shopee/Shopify 跨境工具与店铺运营技能、带货短视频与界面设计、可自托管客服，以及强调证据闸的中文跨境技能包。
- 数据来源：GitHub 搜索 + `repos` API + README 核对；星标与推送时间为 2026-11-23 快照。

### 2026-11-16

- 新增 8 条（标 🆕）：marketingskills、Amazon Selling Partner 官方 Agent 工具包、ebay-mcp、Activepieces、Nexscope eCommerce-Skills / Amazon-Skills、电商视觉文案 Skill、ComfyUI-RMBG。
- 本批侧重：跨境电商平台（Amazon/eBay/多平台）Agent 技能与 MCP、商品图策划与抠图、可自托管的 AI 工作流。
- 数据来源：GitHub 搜索 + `repos` API + README 核对；星标与推送时间为 2026-11-16 快照。

### 2026-11-11

- 新增「线下门店」分类，共 8 条（管伊佳 jshERP、fuint、ShopXO、CRMEB、ICEPOS、Dolibarr、ERPNext、Odoo）。
- 数据来源：GitHub `search/repositories` + `get_repository` + README 核对；星标与 `pushed_at` 为检索当日快照，推送日期已换算 Asia/Shanghai。
- 本批侧重：中小电器店进销存、收银 POS、客户/维修单、微信小程序下单；已标注商用限制与是否需自建服务器。

### 2026-11-03（第一版）

- 全部为新增，共 25 条。
- 数据来源：GitHub `search/repositories` + 公开页面核对；星标与推送时间为检索当日快照，后续会漂移。
- 本版侧重：AI Agent Skills、MCP、浏览器/工作流自动化、跨境电商 SDK、内容与图片流水线、通用效率工具。

---

*免责声明：第三方仓库可能要求 API Key、合规审核或存在安全风险。安装 Skill / MCP 前建议用安全扫描（如 NVIDIA/SkillSpector）并遵守各平台服务条款。*
