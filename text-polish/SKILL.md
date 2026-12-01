---
name: "text-polish"
description: "Polishes Chinese text: removes semicolons, AI-flavored words and hype, fixes Chinese-English spacing, reorders for logic, keeps it concise. Invoke when the user asks to polish, edit, or 润色 any text."
---

# 文本润色

把用户提供的文字改成自然、具体、简洁的表达，去掉 AI 腔和套话。

## 何时使用

用户要求润色、改写、优化、去 AI 味、精简文字，或让文字更通顺、更像真人写的。

## 工作流程

1. 通读原文，确认文体、语气和目标读者。
2. 查一遍 [禁用词索引](references/banned-words.md)，按分类处理硬性替换。
3. 按下面的「硬性规则」调整语序、删冗余、修空格。
4. 复读一遍，确认事实、数据、链接和原意没有改变。
5. 按「输出格式」交付。

## 硬性规则

1. **不用分号**。把分号改成句号或逗号，必要时重写整句。
2. **不用 AI 腔词语**。如「承载」「落地」「赋能」「支撑」，命中即替换为具体、朴素的表达。「能力」这类抽象名词也尽量少用。
3. **中文与英文、数字之间不加空格**，英文单词内部保持正常空格。例如「使用 Python 脚本」改为「使用Python脚本」。
4. **调整语序**。先结论后细节，或按因果、时间顺序排列，让逻辑通顺。
5. **不写浮夸吹嘘和 AI 套话**。删掉「极大地」「全方位」「在当今时代」这类空话，保持真实、具体的人设和语气。
6. **简洁**。删去重复、冗余和可以推断的修饰，不扩写、不补充原文没有的内容。

## 不改动

事实、数据、专有名词、链接和原意保持不变。用户明确指定的风格优先于上述规则。

## 输出格式

默认输出润色后的全文，再附 2 到 5 条简短改动说明。用户只要正文时，只给正文。

## 参考文件

| 文件 | 内容 | 何时读取 |
| --- | --- | --- |
| [banned-words.md](references/banned-words.md) | 禁用词索引与维护约定 | 每次润色前 |
| [words/ai-flavor.md](references/words/ai-flavor.md) | AI 腔、空心词 | 处理规则 2 时 |
| [words/hype.md](references/words/hype.md) | 浮夸吹嘘用词 | 处理规则 5 时 |
| [words/cliches.md](references/words/cliches.md) | 套话开场与收尾 | 处理规则 5 时 |
| [words/punctuation.md](references/words/punctuation.md) | 标点黑名单 | 处理规则 1 时 |
| [examples.md](references/examples.md) | 改写示例，拿不准尺度时参考 | 需要对照时 |

## 扩展

- 加词：在 `references/words/` 对应分类文件末尾加一行。
- 加分类：新建 `references/words/<分类>.md`，在 `banned-words.md` 索引登记，并在上表补一行。
- 加规则：更新本文件「硬性规则」，同时在 `examples.md` 补一组正反例。

词条统一用「禁用词 | 替换建议 | 说明」三列，替换建议优先给具体动词或删法，不要用另一个空词替换空词。
