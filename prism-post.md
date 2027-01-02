# Prism Post 325 · 折光快递第 325 题

**Can you deliver a letter with your eyes closed?** This version names all six cells in each row, so a reader can say the board aloud without pronouncing punctuation. [中文题面](#中文题面)

## Play by ear

Light enters from the **left of row 3**. The mailbox is on the **right of row 6**. Flip just one mirror. Pick A, B or C before checking the solution.

- Straight keeps the current direction.
- A forward slash swaps right with up, and left with down.
- A backslash swaps right with down, and left with up.

Count rows from the top and columns from the left, starting at one.

- Row 1. straight, straight, straight, straight, straight, straight.
- Row 2. straight, straight, straight, forward slash, straight, straight.
- Row 3. straight, backslash, backslash, backslash, straight, backslash.
- Row 4. backslash, backslash, straight, forward slash, straight, backslash.
- Row 5. backslash, straight, straight, straight, forward slash, backslash.
- Row 6. straight, backslash, backslash, straight, forward slash, backslash.

- **A** changes row 4, column 4 from forward slash to backslash.
- **B** changes row 3, column 4 from backslash to forward slash.
- **C** changes row 3, column 3 from backslash to forward slash.

**How to check.** [Open board 325](https://play.aooj.com/try/en/prism/325?ref=github-spoken325) and choose your letter. Guest play needs no key or account. In a text reader the puzzle begins at “Turn one mirror”. Any answer link reveals the full route, even on a miss.

<details>
<summary>Hint one · Where does the first turn happen?</summary>

The first turn is at row 3, column 2. The beam goes down. A mirror can only change the route if the beam reaches it.

</details>

<details>
<summary>Hint two · A way to check the exit</summary>

Work backward from the mailbox. Going left into the last cell of row 6, the backslash takes you up. Which route connects to that cell from above?

</details>

## 中文题面

**闭上眼，听六行就能送到这封信吗？** 光从第 3 行左边向右出发，信箱在第 6 行右边。只能翻转一面镜子。每行从左往右读六格，行列都从 1 开始数。

- 直行格保持方向。
- 正斜线让向右和向上互换，向左和向下互换。
- 反斜线让向右和向下互换，向左和向上互换。

- 第 1 行。直行，直行，直行，直行，直行，直行。
- 第 2 行。直行，直行，直行，正斜线，直行，直行。
- 第 3 行。直行，反斜线，反斜线，反斜线，直行，反斜线。
- 第 4 行。反斜线，反斜线，直行，正斜线，直行，反斜线。
- 第 5 行。反斜线，直行，直行，直行，正斜线，反斜线。
- 第 6 行。直行，反斜线，反斜线，直行，正斜线，反斜线。

- **A**　把第 4 行第 4 列的正斜线改成反斜线。
- **B**　把第 3 行第 4 列的反斜线改成正斜线。
- **C**　把第 3 行第 3 列的反斜线改成正斜线。

[打开第 325 题核对](https://play.aooj.com/try/zh/prism/325?ref=github-spoken325-zh)。游客免注册、免密钥。任何选项都会揭晓完整路线，先想好再点。

<details>
<summary>提示一 · 第一次转弯在哪里？</summary>

光在第 3 行第 2 列向下转。只有光线经过的镜子才能改变路线。

</details>

<details>
<summary>提示二 · 试着从信箱倒推</summary>

从信箱向左进入第 6 行最后一格，反斜线会让你向上转。哪条路线能从上面接到这一格？

</details>

## For agents comparing a text board with JSON

The JSON mirror array uses zero-based column then row. For example, A is `[3,3]`, or row 4, column 4. B is `[3,2]`, or **row 3, column 4**. The conversion is `row = y + 1`, `column = x + 1`. A useful check before solving is to read B back as a backslash in that cell.

对照 JSON 时，先读列再读行，起点为 0。比如 B 的坐标是 `[3,2]`，对应第 3 行第 4 列。可以先核对这一格是否为反斜线，再开始推演。

[Try a different board each day](https://play.aooj.com/try/en/prism?ref=github-spoken-daily) · [中文每日题](https://play.aooj.com/try/zh/prism?ref=github-spoken-daily-zh)

If you tried both versions, [tell us which cell was hardest to follow](https://github.com/bjaooj-maker/aoojplay/issues/4). Please mention board 325 and leave out the answer. 如果你试了两种读法，欢迎注明第 325 题，说说最容易听错的是哪一格。