![微信搭子。把 AI 接进微信，每天收早报，随时跟 AI 聊。中间是按样刊还原的微信对话。](/../readme-media/cover.png)

# 微信搭子 · 让 Codex 把 AI 接进微信

**每天中午 12 点，微信里多一份 AI 早报。** 看到「用手机就能试 App」，直接回一句「我下周面试，零基础能做个什么作品？」AI 就在这个对话里回答你。

**云端版在 Cloudflare 免费额度内 0 元。** 不用租服务器，不用买 OpenAI API。每天写早报、做长图、和你聊天，都不扣你的 ChatGPT 或 Codex 额度。

**你把 ZIP 发给 Codex，它负责检查、安装、部署和排错。** 你按提示登录授权、用微信扫码，再问一句「你是谁」验证连接。全程不用敲命令。

**[↓ 下载 weixin-dazi-daily.zip · 约 1.14 MB](https://github.com/CC-NativeLab/weixin-dazi-daily/blob/main/weixin-dazi-daily.zip?raw=true)**

![0 元。用自己的 Cloudflare 免费额度收早报、看长图、和 AI 聊天，云端日常运行不扣个人 ChatGPT 或 Codex 额度。](/../readme-media/stack.png)

![云端版使用示意。把 ZIP 发给 Codex，按提示登录、扫码，再去微信问「你是谁」。右侧是连接成功页。](/../readme-media/start.png)

把 ZIP 或下面的项目链接发给能操作本机的 Codex，它会自动安装 Skill，接着帮你连微信。也可以附上你的偏好，比如「用我自己的 Cloudflare，电脑关了也想收早报」。

```text
https://github.com/CC-NativeLab/weixin-dazi-daily
```

**想用图里的头像和名字？** 助手接通后会自我介绍为 `cicilab`。微信里的头像和备注要自己设一次。用手机打开并保存[配套头像](https://raw.githubusercontent.com/CC-NativeLab/weixin-dazi-daily/readme-media/cicilab.png)，打开 ClawBot 对话，依次点右上角的设置和「…」，选择「头像」和「备注名」。没有这些选项也能照常收报、聊天。

## 每天在微信读 AI 早报

![通勤场景海报。中午 12 点，微信收早报。先看标题，感兴趣再点开长图。](/../readme-media/poster-morning.png)

午休时先扫一眼标题。哪条和你有关，点开紧跟着的长图，看具体例子和消息来源。

![微信收报界面还原。左侧是实测的六条简讯和同一期图片，右侧是随包长图的开头。](/../readme-media/result-brief.png)

- **什么时候发？** 默认每天北京时间中午 12 点截稿，先发简讯，再发长图。每期选取从昨天中午 12 点到今天中午 12 点前首次公开的消息。安装时可以自己选时间，每期都覆盖截稿前 24 小时。目标是 6 到 10 条，新闻少就少选，没有合适的就跳过。
- **错过了怎么办？** 云端版当天还没发过，到了设定时间（默认中午 12 点），在微信里发「早报」就能补领。
- **怎么接着收？** 看完回一句「收到」或发个表情。微信回复窗口从你最近一次发消息算起，有效期 24 小时。单独续期不会消耗 AI 额度，也不会多回一条。

## 直接在微信里和 AI 聊

![晚间聊天场景海报。想问 AI，直接发微信。从今天的新闻，聊到明天的面试。](/../readme-media/poster-chat.png)

同一条新闻，回「1」看它怎么用，问「零基础做什么小作品适合面试？」就能得到一个可以动手做的选题。

![微信问答界面还原。左边是云端版用样刊返回的编号解读，右边是 Mac 版 Codex 对面试问题的实测回答。](/../readme-media/result-answer.png)

回编号会直接取出当天的解读，省一次模型调用。**不聊新闻也可以**，比如问「怎么用一句话说清楚什么是大模型？」每次只带上你这句提问和当天的公开早报，接着聊时带上编号或关键词就好。

**关了电脑还能用吗？** 可以。选云端版，程序跑在你自己的 Cloudflare 账号里。我们合上 Mac 后，用手机微信提问，收到了回答。

**免费额度怎么算？** 云端默认用 Cloudflare 的 [AI 模型](https://developers.cloudflare.com/workers-ai/platform/pricing/)、[浏览器出图](https://developers.cloudflare.com/browser-run/pricing/)和[消息服务](https://developers.cloudflare.com/durable-objects/platform/pricing/)。免费额度按账号共享，用完可能暂停。首次请 Codex 安装、后续请它维护，或选 Mac 本地版做早报和问答，才可能用到你的 Codex 额度。

**接入前**，确认微信里能用 ClawBot。Codex 会检查 Python 3.9+ 和云端版需要的 Node.js 22+。如果选 Mac 本地版，电脑睡醒联网后可以补当天的早报。两个版本选一个就够了。

图中微信界面按样刊和程序实测问答还原，完整长图见包内的 `docs/sample.png`。创作者 **cicilab**　·　独立项目，与微信官方无隶属关系。代码采用 MIT 许可，品牌和头像除外。

**[↓ 下载 weixin-dazi-daily.zip · 约 1.14 MB](https://github.com/CC-NativeLab/weixin-dazi-daily/blob/main/weixin-dazi-daily.zip?raw=true)**

如果它帮你省下了刷新闻的时间，欢迎点一颗星 ⭐

