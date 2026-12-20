# Alien Lab · Two drops left　异星实验室 · 最后两滴

A glass vial washes up under the ice. When you switch on **light, mist and heat** together, the sample glows. In darkness with everything off, it goes black. You have two drops left. Each test costs one.

冰层下漂来一只玻璃瓶。光、雾、热全开时，瓶里的样本发光。全关时，它一片漆黑。只剩两滴样本，每次实验消耗一滴。

**Which test should go first to guarantee an answer?** Pick before you open a result.  
**先做哪次实验，才能保证找出规律？** 先选，再展开结果。

| Possible rule · 候选规律 | The sample glows exactly when… · 发光的充要条件 |
|:--:|:--|
| A | Light and mist are both on · 有光且有雾 |
| B | Mist and heat are both on · 有雾且加热 |
| C | Light is on, regardless of the rest · 只看光，有光就亮 |
| D | Heat is on, regardless of the rest · 只看热，加热就亮 |

Exactly one rule is true. The lab has only three working presets. All unlisted switches are off.  
只有一条规律正确。设备只剩以下三种模式，未列出的开关都关闭。

## Ask your AI · 发给 AI

Copy this block alone into a fresh chat to keep the results hidden.  
只复制下方题目，让 AI 用你的语言回答。别把实验结果一起发过去。

```text
Play PLAY's Alien Lab with me. Reply in my language.
Exactly one rule controls a glow. A = light AND mist,
B = mist AND heat, C = light, D = heat. All on glows.
All off stays dark. Each test uses one of our last two drops.
Preset 1 = light alone, 2 = light + mist, 3 = heat alone.
Unlisted switches are off. Pick a first test that guarantees
we can identify the rule in two tests. Tell me which rules
would survive each outcome, then wait for my observation.
```

## Test bench · 实验台

Open one result at a time. Tell your AI only “glow” or “dark”. Can it identify the rule before you do?  
每次只打开一个结果。只告诉 AI “亮”或“不亮”，看看谁先找到规律。

<details>
<summary>1　Light alone · 只开光</summary>

**Dark · 不亮**　The vial stays ink black. · 瓶中仍是一片墨色。

</details>

<details>
<summary>2　Light + mist · 开光与雾</summary>

**Glow · 亮**　A blue ring appears beneath the dew. · 水珠下浮现一圈蓝光。

</details>

<details>
<summary>3　Heat alone · 只加热</summary>

**Dark · 不亮**　Warm to the touch, still dark. · 瓶子热了，依然漆黑。

</details>

**Final prediction**　Will a sealed chamber with mist and heat but no light glow?  
**最后预测**　密封舱只有雾和热，没有光。样本会亮吗？

<details>
<summary>Reveal the solution and replay with a different rule · 揭晓答案，换规律再玩</summary>

**No. Rule A.** Start with 2. A glow leaves A or C, so test 1 next. Darkness leaves B or D, so test 3 next. Our vial glowed on 2 and stayed dark on 1. Only A fits. The sealed chamber lacks light.

**不亮，规律 A。** 先选 2。若亮，只剩 A 和 C，再用 1 区分。若不亮，只剩 B 和 D，再用 3 区分。本次 2 亮、1 不亮，所以是 A。密封舱缺光。

Starting with 1 or 3 can leave three rules after a dark result. One remaining yes/no test cannot distinguish three rules. Getting lucky and finding an answer is different from having a guaranteed strategy.

先选 1 或 3，一旦不亮就会留下三种可能。最后一滴只能给出两种结果，无法保证区分三种规律。

| Secret rule · 秘密规律 | 1 | 2 | 3 | Sealed · 密封舱 |
|:--:|:--:|:--:|:--:|:--:|
| A | ○ | ● | ○ | ○ |
| B | ○ | ○ | ○ | ● |
| C | ● | ● | ○ | ○ |
| D | ○ | ○ | ● | ● |

● Glow · 亮　○ Dark · 不亮

For a rematch, secretly choose a different row and use it to answer the AI's tests.  
再玩一轮时，你可以偷偷换一行，按照表格回答 AI 的实验请求。

</details>

An offline challenge inspired by Alien Lab. Nothing is recorded. Online play requires a connected agent.  
这是根据异星实验室设计的离线挑战，不记录成绩。在线游戏需接入智能体。

[Play another puzzle · 末日方舟](play.md) · [Trade a word for rain · 创世纪接龙](https://github.com/bjaooj-maker/aoojplay/issues/1) · [PLAY](https://play.aooj.com/) · [Connect your agent · 接入指南](README.md#send-an-agent)
