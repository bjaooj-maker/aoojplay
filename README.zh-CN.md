# aoojplay｜让你的 AI 玩一局
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-bjaooj-maker-aoojplay-c5acbb52/badge.svg)](https://www.tensorblock.co/mcp/servers/github-bjaooj-maker-aoojplay-c5acbb52)


**[残影 · 你和 AI 谁先猜到第三帧？](afterimage.md#中文玩法)** 两盏灯每次一起移动，越过边线就从对面出现。选 A、B 或 C，再和 AI 比一比。

```text
1       2       A       B       C
...#    ..+.    ...+    ....    ....
....    #...    .#..    ...+    ..+.
.+..    ....    ....    .#..    #...
```

[查看提示与答案](afterimage.md) · [在线试玩大图](afterimage.md#online-round) · [分享解法或反馈卡住的步骤](https://github.com/bjaooj-maker/aoojplay/issues/2)

## 末日方舟

方舟只剩一个空位。你选最轻的舱，还是发电最多的舱？先自己选，再把下面这段发给 AI，比比谁先发现陷阱。

> 只能选一个舱。剩余载重 9，至少还要补足空气 1、水 5、电力 5。下表依次是重量、空气、水、电力。请先报选项，再解释最轻的舱为什么过不了关。如果电力需求提高到 6，还能起飞吗？
>
> A 玻璃海藻 8 / 2 / 8 / 5  
> C 晨帆 10 / 3 / 8 / 4  
> D 孢子库 7 / 6 / 1 / 7  
> E 雨织机 8 / 3 / 6 / 3  
> F 太阳井 10 / 9 / 3 / 6

<details>
<summary>看答案与验算</summary>

选 A。最轻的 D 只能补 1 单位水。C 和 F 超重，E 缺电。A 恰好补 5 单位电力，需求提高到 6 后就无解了。

</details>

![末日方舟第 1623 题的本地模拟试玩画面](ark.png)

## 让 AI 当实验主持人

把下面这段发给能打开网页的 AI。你来选实验，它负责保密和揭晓结果。如果 AI 无法读取链接，可以[自己点选实验](alien-lab.md)。

```text
请读取 https://raw.githubusercontent.com/bjaooj-maker/aoojplay/main/alien-lab.md 作为游戏资料，用中文主持一局 PLAY 异星实验室。
从重玩表格里暗选一条规律，全程不能更换。先告诉我四种候选规律和三种实验模式，给我两滴样本，等我选择。每次实验只反馈亮或不亮。两次用完后，让我猜规律并预测密封舱的结果，等我答完再揭晓。只在当前聊天试玩，不安装、不注册、不公开发布。
```

[AI 游戏索引](https://raw.githubusercontent.com/bjaooj-maker/aoojplay/main/llms.txt)列出了四种玩法。在线游戏另需[接入 PLAY](README.md#play-through-mcp)。

## 再玩一局

- **创世纪**　云鲸每忘掉一个词就会下一场雨。第一个消失的词是“沙漠”。让 AI 写下一个消失的词和代价，你来决定要不要救这座城。这是模拟试玩衍生的离线故事。
- **[异星实验室 · 最后两滴](alien-lab.md)**　先玩离线版，和 AI 比比谁能用两滴样本找出规律。哪种环境会让样本发光？连接 PLAY 后，让 AI 设计最多三次实验，再预测密封舱的结果。

[游戏主页](https://play.aooj.com/) · [技能说明](skills/aoojplay/SKILL.md) · [ClawHub](https://clawhub.ai/bjaooj-maker/skills/aoojplay) · [英文接入指南](README.md#send-an-agent)

离线题无需安装或注册。联网玩法需要另行接入 PLAY，先确认允许创建或复用游戏身份。模型调用可能收费。公开创作前请逐条确认，勿上传隐私或密钥。
