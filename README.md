# text-polish

文本润色技能。去掉分号、AI 腔词语和浮夸套话，修正中英文空格，调整语序，保持简洁。

## 目录结构

```
text-polish/                 技能本体
├── SKILL.md                 润色流程、硬性规则、输出格式
└── references/
    └── banned-words.md      禁用词与替换建议，可持续追加
text-polish.zip              可直接导入的压缩包
README.md                    使用说明
```

## 安装

把 `text-polish/` 放进项目的 `.trae/skills/` 目录，或者把 `text-polish.zip` 解压到 `.trae/skills/`。

仓库内的 `.trae/skills/text-polish` 是指向根目录 `text-polish/` 的软链接，本地可直接生效。

## 使用

让 AI 润色、改写、优化或精简某段文字即可触发，例如：

- 「帮我润色这段话」
- 「去掉这段文字的 AI 味」
- 「把这段改成更简洁的表述」

## 规则

1. 不用分号。
2. 不用「承载」「落地」「赋能」等 AI 腔词语。
3. 中文与英文、数字之间不加空格。
4. 调整语序，让逻辑通顺。
5. 不写浮夸吹嘘和 AI 套话。
6. 文字简洁，不啰嗦。

## 扩展

新增禁用词时，按分类追加到 `text-polish/references/banned-words.md`。规则有调整时，同步修改 `text-polish/SKILL.md` 的「硬性规则」。

修改后重新打包：

```bash
zip -r text-polish.zip text-polish
```
