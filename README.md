# text-polish

文本润色技能。去掉分号、AI 腔词语和浮夸套话，修正中英文空格，调整语序，保持简洁。

## 目录结构

```
text-polish/                 技能本体
├── SKILL.md                 触发条件、工作流程、硬性规则
└── references/
    ├── banned-words.md      禁用词索引与维护约定
    ├── examples.md          改写示例
    └── words/
        ├── ai-flavor.md     AI 腔、空心词
        ├── hype.md          浮夸吹嘘
        ├── cliches.md       套话开场与收尾
        └── punctuation.md   标点黑名单
text-polish.zip              可直接导入的压缩包
README.md                    使用说明
```

## 安装

把 `text-polish/` 放进项目的 `.trae/skills/` 目录，或者把 `text-polish.zip` 解压到 `.trae/skills/`。

## 使用

让 AI 润色、改写、优化或精简某段文字即可触发，例如：

- 「帮我润色这段话」
- 「去掉这段文字的 AI 味」
- 「把这段改成更简洁的表述」

## 规则

1. 不用分号。
2. 不用「承载」「落地」「赋能」「支撑」等 AI 腔词语，「能力」这类抽象词尽量少用。
3. 中文与英文、数字之间不加空格。
4. 调整语序，让逻辑通顺。
5. 不写浮夸吹嘘和 AI 套话。
6. 文字简洁，不啰嗦。

## 扩展

新增禁用词时，按分类追加到 `text-polish/references/words/<分类>.md`，词条保持「禁用词 | 替换建议 | 说明」三列。

新增分类时，新建 `words/` 下的文件，并在 `banned-words.md` 索引和 `SKILL.md` 的参考文件表中登记。

规则有调整时，同步修改 `SKILL.md` 的「硬性规则」，并在 `examples.md` 补一组正反例。

修改后重新打包：

```bash
zip -r text-polish.zip text-polish
```
