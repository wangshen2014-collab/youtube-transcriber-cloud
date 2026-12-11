# 转录资料库

按节目或视频查找；有合并版时优先阅读合并版。合并版仅覆盖已上传内容，不代表原视频完整。

[工具和使用说明](https://github.com/wangshen2014-collab/youtube-transcriber-cloud) · [旧版 Actions 结果](LEGACY.md)

TXT 用于阅读和交给 ChatGPT，SRT 用于时间定位，JSON 保存转录配置、语言和时长等报告信息。

## 存放规则

`catalog/` 是阅读目录；`jobs/` 保存实际结果；`batches/` 和 `collections/` 保存旧批次记录；`progress/` 是未完成检查点。源音频另在 Releases 或本地，不在本分支。核验合并成功后只保留合并结果，分段去重信息保存在 `retired-parts.json`。

## 科技节目（EP 系列）

| 节目／视频 | 版本 |
| --- | --- |
| [EP146 - 市值只有 NVIDIA 的 1%，卻想挑戰 AI 晶片霸主：深度解析 Cerebras](catalog/37f12c206bcc8e3c.md) | 合并版 1 |
| [EP148 - Kimi K3 震撼矽谷！真的這麼強嗎？](catalog/6b8e118bd6e45426.md) | 合并版 1 |
| [EP150 - SpaceX 真的追上了！Google 危險了？Meta 重返開源｜Bonus：哈利的氛圍學院正式上線！](catalog/a4f37179667474c2.md) | 合并版 1 |
| [EP151 - NVIDIA 的 CUDA 護城河消失中，但老黃早已想到下一步？AI 輔助的個人化 mRNA 癌症療法來了！](catalog/e7355a68e4e1952d.md) | 合并版 1 |
| [EP153 - GPT-6 Astra 強到離譜（大部分情況）](catalog/34838319719513d7.md) | 合并版 1 |
| [EP155 - 席捲 AI 圈的 Jev，到底在紅什麼？AI Agent 真的要大改了嗎？](catalog/7063f02270f8b8d1.md) | 合并版 1 |
| [EP157 - AI Agent 大戰全面開打！深度解析 OpenAI Dots、Muse、Grok Bot、Instinct](catalog/72ae9605d2100bb1.md) | 合并版 1 |
| [EP158 - AI 越來越聰明，硬體跟得上嗎？從供電瓶頸到人形機器人 _ 專訪 英飛凌台灣董事總經理陳志豪](catalog/5794c3a94f5f09cb.md) | 合并版 1 |
| [EP160 - AI 時代的公司將徹底改變！一個人如何創造百倍價值？Anthropic、SpaceXAI 已經讓我們看見答案！](catalog/9a331ae474a4edeb.md) | 合并版 1 |

## 投资、经济与访谈

| 节目／视频 | 版本 |
| --- | --- |
| [2026-11-09_视野环球财经_NVDA_AMD_TSM_SPY_QQQ_CRWV_行情与仓位](catalog/a700351ee456a2d7.md) | 单项结果 1 |
| [2026-11-09_视野环球财经_高精度_行情_CTA与仓位_NVDA_AMD_TSM_SPY_QQQ_CRWV](catalog/f813d58c4fe9deb9.md) | 单项结果 1 |
| [2026-11-10_视野环球财经_高精度_Anthropic_IPO_MSFT_CRWV_软银_GEV](catalog/d671d009ea0dd327.md) | 单项结果 1 |
| [2026-11-11_视野环球财经_高精度_NVDA风暴_持仓与反弹计划](catalog/65f123432727a3b0.md) | 单项结果 1 |
| [2026-11-12_Henry_Nvidia股价与抄底价位_中高精度](catalog/c3f0945755cc7451.md) | 单项结果 1 |
| [2026-11-12_MoneyLove_英伟达12倍PE_中高精度](catalog/61ffc3dd96382e16.md) | 单项结果 1 |
| [2026-11-12_视野环球财经_高精度_NVDA持仓_QQQ空头_对冲基金仓位](catalog/0c566b9649c2bd5c.md) | 单项结果 1 |
| [2026-11-13_视野环球财经_高精度_循环信贷_半导体_AMD_AVGO_MRVL_TSM](catalog/db1888cb702e7814.md) | 单项结果 1 |
| [2026-11-13_转录_记者易速利_黄仁勋风波_普通精度](catalog/2599ca9109dd0113.md) | 单项结果 1 |
| [2026-11-14_转录_TerryChen_中高精度_黄仁勋辞职_Nvidia](catalog/6a748a904b777d72.md) | 单项结果 1 |
| [2026-11-14_转录_言究院_中高精度_黄仁勋辞职_市场周报](catalog/5358f62ca460a358.md) | 单项结果 1 |
| [2026-11-16_转录_MoneyLove_中高精度_谷歌TPU_Anthropic_Meta](catalog/6e293229ee95cb74.md) | 单项结果 1 |
| [2026-11-17_视野环球财经_高精度_NVDA采购_担保承诺_NeoCloud_SPY](catalog/9dd5d7ce2bc61715.md) | 单项结果 1 |
| [2026-11-19_视野环球财经_高精度_SPY反转破位_关键点位_个人持仓计划](catalog/afdbb41873aee00c.md) | 单项结果 1 |
| [2026-11-20_视野环球财经_高精度_踩踏暴跌_好坏消息_后市判断](catalog/6bba77fd61b6e5d1.md) | 单项结果 1 |
| [2026-12-04_视野环球财经_高精度_2018反弹陷阱_OpenAI_JPM_NVDA](catalog/d0ba3568fd1aa286.md) | 单项结果 1 |
| [2026-12-09_视野环球财经_高精度_沃什放鹰_NVDA_10Q_AMZN_MSFT](catalog/8131832decb80585.md) | 单项结果 1 |
| [2026-12-10_视野环球财经_高精度_全线溃败与后市](catalog/22c2ad43316344f1.md) | 单项结果 1 |
| [AI泡沫破灭？中国股市为何跌的这么惨？](catalog/5134964acba8c609.md) | 单项结果 1 |
| [Passive Income Expert_ Buying A House Makes You Poorer Than Renting!](catalog/a14ad43679749365.md) | 合并版 1 |
| [【2026-10-30最新】 付鹏最新判断 AI最残酷的阶段可能已经开始 家底先烧光了](catalog/36790522588c773c.md) | 单项结果 1 |
| [【频道 Decoding Finance】付鹏_黄金VS_AI_中高精度](catalog/91253529450c904b.md) | 单项结果 1 |
| [【频道 Henry 的慢思考】民主党大胜，终结AI超级周期？](catalog/f515a50b5e755686.md) | 单项结果 1 |
| [【频道 Henry 的慢思考】美股急速48小时，从天堂到地狱只用了6分钟！](catalog/7e4c4439f96c49dd.md) | 单项结果 1 |
| [【频道 Henry 的慢思考】黄仁勋_间谍门__一段婚外情背后的芯片走私链](catalog/59862750d27cbf1b.md) | 单项结果 1 |
| [【频道 MaskFinance】三期独立视频合并_中高精度](catalog/b9503eb3e698b1f2.md) | 合并版 1 |
| [【频道 MaskFinance】救市与融资保证金_美联储加息预期_两期合并_中高精度](catalog/a73732269eab4425.md) | 合并版 1 |
| [【频道 MaskFinance】黄金深度调整_中高精度](catalog/8a9d45460baa8ce6.md) | 单项结果 1 |
| [【频道 Terry Chen 泰瑞】45天蒸發10兆美元_AI泡沫終於要破了嗎_高精度](catalog/4f0d64368344a4fb.md) | 单项结果 1 |
| [【频道 Terry Chen 泰瑞】AI 終於要崩盤了嗎？美國中期選舉大爆雷](catalog/2366e05da4ef5ea8.md) | 单项结果 1 |
| [【频道 Terry Chen 泰瑞】突發：黃仁勳出軌中國美女間諜，Nvidia 投資人該擔心什麼？](catalog/20d51c3639948b89.md) | 单项结果 1 |
| [【频道 The Diary Of A CEO】James Talarico - Here Is How They Designed The System To Keep You Poor!](catalog/7e7c57c4a931120c.md) | 合并版 1 |
| [【频道 The Diary Of A CEO】Steve Eisman - The Man Who Predicted The Last Crash WARNS A Recession Starts If These 2 Fail!](catalog/0a826b23684741b2.md) | 合并版 1 |
| [【频道 孙富贵】全球泡沫爆了，AI的需求被高估_中高精度](catalog/d6b458c5d21c6216.md) | 单项结果 1 |
| [【频道 孙富贵】就业形势太差了，怎么办_](catalog/c358a20ec9eb4e18.md) | 单项结果 1 |
| [【频道 孙富贵】巴菲特，再见！](catalog/69573f117a0e889a.md) | 单项结果 1 |
| [【频道 孙富贵】黄仁勋出大事了：承认出轨，恋上女间谍？](catalog/5c58c8395e5f1c32.md) | 单项结果 1 |
| [【频道 小岛大浪吹-非正经政经频道】【小岛浪吹】一个视频讲清楚中国的税，让你了解中国的斩杀线](catalog/be9f6b25ff80298d.md) | 单项结果 1 |
| [【频道 王志安】黄仁勋：中共美女间谍疑云？｜英伟达｜黄乐Alice Huang｜特朗普｜FBI｜卢比奥｜B200显卡｜王局拍案20261109](catalog/fcbb2fe6f5022cb5.md) | 单项结果 1 |
| [【频道 老汤美股财经】芯片股大崩盘_还能涨回去吗_抄底机会or陷阱_高精度](catalog/d070045fdf27969f.md) | 单项结果 1 |
| [【频道 视野环球财经】美股 半导体打爆，还能玩吗？AMZN、MSFT为何大涨？NVDA、TSM、GOOG、ISRG持仓计划！](catalog/544559d16c0634ad.md) | 单项结果 1 |
| [【频道 视野环球财经】美股 异常资金推动滚雪球下跌！好消息，坏消息！计划内建仓一只股票！SOXX、QQQ、SPY、TSM、APP！](catalog/5b13e9859907ba3b.md) | 单项结果 1 |
| [【频道 马方说管理】股市黄金白银石油加密货币崩盘_更大灾难将来临吗_高精度](catalog/3cac2b0d578df782.md) | 单项结果 1 |
| [两期美股节目_前科技股跳水_后天塌了_高精度合并](catalog/fee1474a40e88d26.md) | 合并版 1 |
| [但斌：AI投资机会和布局](catalog/2339dc488ab1fe63.md) | 合并版 1 |
| [但斌：错失一个时代比泡沫更贵](catalog/fd69a4a2c69a15dd.md) | 合并版 1 |
| [再次提醒：AI泡沫离破裂不远了【汤山老王】](catalog/4f5063d9406573d4.md) | 单项结果 1 |
| [完整转录](catalog/7e2579b0e6ee406f.md) | 单项结果 1 |
| [对话孙宇晨：年轻人如何抓住AI时代的机会？](catalog/f634f8821a400cec.md) | 合并版 1 |
| [支撑AI繁荣的红灯和绿灯](catalog/4e95f3e136cbe888.md) | 单项结果 1 |
| [科技股暴跌，抄底机会到了吗？](catalog/3e050f4bbbc3f0af.md) | 单项结果 1 |
| [美股 MSFT AI货币化成功上岸！GOOG鼻青脸肿，等一个季度！对半导体影响！ ［large-v3 高精度校对］](catalog/9ec14616fa4e7ba0.md) | 单项结果 1 |
| [美股 半导体SOXX成分股全阵亡！后面怎么玩？注意事项！](catalog/20d5d14a512adee2.md) | 单项结果 1 |
| [美股 天塌了？应该买还是卖？11月三大风险事件！](catalog/480be387f0c8b1bf.md) | 单项结果 1 |
| [美股 科技股跳水锦标赛！AMZN、INTC跟随！ QQQ、SOXX多空博弈得如何？MSFT发债回吐，又不行了吗？](catalog/bad0746598a06b81.md) | 单项结果 1 |
| [美股黑色星期五，是抄底还是雪崩前的回光返照？](catalog/0d2608594adef4a2.md) | 单项结果 1 |
| [老周横眉_Anthropic上市_招股书与IPO_高精度](catalog/bc3ebfbdf0bee5ef.md) | 合并版 1 |

## 教育与访谈

| 节目／视频 | 版本 |
| --- | --- |
| [对话儿童心理专家：AI时代小孩还要出国吗？](catalog/74bbc2315efd2813.md) | 单项结果 1 |

## 测试样例

| 节目／视频 | 版本 |
| --- | --- |
| [批量功能验证-英文一](catalog/e91b65d829fd7928.md) | 单项结果 1 |
| [批量功能验证-英文二](catalog/f18882c5df6d5417.md) | 单项结果 1 |

## 批次归档

- [batches/20261020-4094f7a-3967a75446](batches/20261020-4094f7a-3967a75446/README.md)
- [batches/20261021-268016286e](batches/20261021-268016286e/README.md)
- [batches/20261101-fupeng-24ba91301e](batches/20261101-fupeng-24ba91301e/README.md)
- [batches/20261101-passive-income-54a82e726b](batches/20261101-passive-income-54a82e726b/README.md)
- [collections/20261106-ai-midterms-finance](collections/20261106-ai-midterms-finance/README.md)
- [collections/528db679cde57bd2d2d17f94](collections/528db679cde57bd2d2d17f94/README.md)
- [collections/视野环球财经](collections/%E8%A7%86%E9%87%8E%E7%8E%AF%E7%90%83%E8%B4%A2%E7%BB%8F/README.md)
- [collections/黄仁勋出轨事件](collections/%E9%BB%84%E4%BB%81%E5%8B%8B%E5%87%BA%E8%BD%A8%E4%BA%8B%E4%BB%B6/README.md)

最新保存：[2026-12-04｜高精度｜2018反弹陷阱、OpenAI降速与JPM资本支出前景](jobs/7e3e6d48bbb2c5d314973292/README.md)
