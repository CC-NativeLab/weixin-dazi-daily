![微信搭子。把 AI 接进微信，每天收早报，随时跟 AI 聊。中间是按样刊还原的微信对话。](/../readme-media/cover.png)

# 微信搭子 · 让 Codex 把 AI 接进微信

**每天中午 12 点，微信里多一份 AI 早报。** 先看简讯，再点开长图。有 ClawBot，直接回一句，AI 就在这个对话里回答你。

**微信里找不到 ClawBot？也能收。** 用 Mac 把早报发到自己的「文件传输助手」，点简讯里的链接就能接着聊。电脑不常开，也可以只用手机网页看报、提问。

**把项目链接或 ZIP 发给电脑上的 Codex。** 它会检查已有连接和微信支持情况，帮你选好接入方式。你按提示登录、授权，全程不用敲命令。

**有 ClawBot，推荐云端版。** 在你自己的 Cloudflare 免费额度内，日常运行 0 元。不用租服务器，不用买 OpenAI API。每天写早报、做长图、和你聊天，都不扣你的 ChatGPT 或 Codex 额度。

**[↓ 下载 weixin-dazi-daily.zip · 约 4.25 MB](https://github.com/CC-NativeLab/weixin-dazi-daily/blob/main/weixin-dazi-daily.zip?raw=true)**

![0 元。用自己的 Cloudflare 免费额度收早报、看长图、和 AI 聊天，云端日常运行不扣个人 ChatGPT 或 Codex 额度。](/../readme-media/stack.png)

![云端版使用示意。把 ZIP 发给 Codex，按提示登录、扫码，再去微信问「你是谁」。右侧是连接成功页。](/../readme-media/start.png)

把 ZIP 或下面的项目链接发给能操作本机的 Codex，它会自动安装 Skill，检查微信能用哪种方式。也可以附上你的偏好，比如「电脑关了也想收早报」。

```text
https://github.com/CC-NativeLab/weixin-dazi-daily
```

Codex会优先沿用现有连接。确认微信没有 ClawBot 插件，或配对时微信明确提示不支持，就会走同一个包里的备用方案。若提示只出现在手机上，把提示原话告诉 Codex 即可，无需提供二维码或验证码。扫码过期、网络异常会先排查。

**想用图里的头像和名字？** 助手接通后会自我介绍为 `cicilab`。微信里的头像和备注要自己设一次。用手机打开并保存[配套头像](https://raw.githubusercontent.com/CC-NativeLab/weixin-dazi-daily/readme-media/cicilab.png)，打开 ClawBot 对话，依次点右上角的设置和「…」，选择「头像」和「备注名」。没有这些选项也能照常收报、聊天。

## 每天在微信读 AI 早报

![通勤场景海报。中午 12 点，微信收早报。先看标题，感兴趣再点开长图。](/../readme-media/poster-morning.png)

午休时先扫一眼标题。哪条和你有关，点开紧跟着的长图，看具体例子和消息来源。

![微信收报界面还原。左侧是实测的六条简讯和同一期图片，右侧是随包长图的开头。](/../readme-media/result-brief.png)

默认每天北京时间中午 12 点截稿，选取过去 24 小时首次公开的消息。目标是 6 到 10 条，少就少发，没有合适的就跳过。

**没有 ClawBot，怎么收、怎么问？**

1. **收报。** 你授权后，Mac 上的 Codex 把简讯和同一期长图发到本人的文件传输助手。手机上会显示为自己发出的两条消息。投递时 Mac 需联网、解锁，微信已登录，Codex 能操作桌面并运行本机定时任务。
2. **追问。** 点简讯末尾的个人链接，进入网页再回编号或提问。直接给文件传输助手发消息不会触发 AI 回复。个人链接请自己保管，拿到链接的人也能使用你的额度。
3. **少用额度。** 备用版固定中午 12 点出刊，通常 12:03 检查一次。临时没发成，才按需在 17:03、22:03 补查。无法自动调整任务的客户端可设每天固定三次。检查可能消耗 Codex 额度。若中午电脑休眠，可能错过当日投递。

只用网页就不需要定时唤起 Codex，微信也不会主动收到消息。网页每天最多 40 次服务器问答，回编号看解读不计次数。追问可带上本页最近三轮对话。包内 `fallback/docs/demo.html` 可以离线体验预设问答。

## 用 ClawBot 直接在微信里和 AI 聊

![晚间聊天场景海报。想问 AI，直接发微信。从今天的新闻，聊到明天的面试。](/../readme-media/poster-chat.png)

同一条新闻，回「1」看它怎么用，问「零基础做什么小作品适合面试？」就能得到一个可以动手做的选题。

![微信问答界面还原。左边是云端版用样刊返回的编号解读，右边是 Mac 版 Codex 对面试问题的实测回答。](/../readme-media/result-answer.png)

回编号会直接取出当天的解读，省一次模型调用。**不聊新闻也可以**，比如问「怎么用一句话说清楚什么是大模型？」每次只带上你这句提问和当天的公开早报，接着聊时带上编号或关键词就好。

**怎么每天接着收？** 在 ClawBot 里回一句「收到」或发个表情，就能把会话续期 24 小时，不消耗问答额度。安装时可以自选截稿时间。云端版当天到了时间还没发过，可以在这个对话里发「早报」补领。

**关了电脑还能用吗？** 可以。选云端版，程序跑在你自己的 Cloudflare 账号里。我们合上 Mac 后，用手机微信提问，收到了回答。

**免费额度怎么算？** 云端默认用 Cloudflare 的 [AI 模型](https://developers.cloudflare.com/workers-ai/platform/pricing/)、[浏览器出图](https://developers.cloudflare.com/browser-run/pricing/)和[消息服务](https://developers.cloudflare.com/durable-objects/platform/pricing/)。免费额度按账号共享，用完可能暂停。请 Codex 安装、维护，选 ClawBot 的 Mac 本地版做早报和问答，或用备用版定时投递，都可能用到你的 Codex 额度。

**装过独立版？** 告诉 Codex「帮我升级微信搭子，保留今天的投递记录」。它会核对旧服务，获准后原地更新定时任务，避免两边重复发报。

## 一条 AI 早报发到微信前，AI 和程序怎样分工？

![微信搭子云端直连版流程图。程序核对 AI 改写的内容，先发简讯再发长图。读者回编号就能查到当期解读和来源。](/../readme-media/architecture.png)

如果 AI 把「100 名受邀用户」写成「1000 名」，程序会对照来源标题和摘要拦下这条简讯，在预算允许时只让 AI 改写一次，复核仍不通过就舍弃这条。想核对全文，在微信里回复新闻编号，有可用链接时就能点开原文。

图中微信界面按样刊和程序实测问答还原，完整长图见包内的 `docs/sample.png`。创作者 **cicilab**　·　独立项目，与微信官方无隶属关系。代码采用 MIT 许可，品牌和头像除外。

**[↓ 下载 weixin-dazi-daily.zip · 约 4.25 MB](https://github.com/CC-NativeLab/weixin-dazi-daily/blob/main/weixin-dazi-daily.zip?raw=true)**

如果它帮你省下了刷新闻的时间，欢迎点一颗星 ⭐

