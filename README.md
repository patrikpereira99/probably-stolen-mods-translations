# Probably Stolen mods: translations

Text files of my Probably Stolen mods on the Steam Workshop. Corrections and polish are welcome, especially from native speakers.

- `MaisClientes/` - [More Customers: The Neighborhood](https://steamcommunity.com/sharedfiles/filedetails/?id=3854554417)

## How to contribute

1. Open the file for your language (`en.csv`, `ptBR.csv`, `zh.csv`, `ja.csv`, `ru.csv`, `pl.csv`, `de.csv`, `es.csv`, `fr.csv`).
2. Each line is `key,"text"`. Change only the text inside the quotes. Keep the key, the quotes and the line order.
3. Keep placeholders such as `{0}` or `{name}` exactly as they are.
4. Lines starting with `#` are comments; you can ignore them (including the "do not edit below" note, which is for my own tools).
5. Open a pull request. Small PRs (one character, one storyline) are easier to review than one huge PR.

## New languages

The game menu also lists Italian (`it`) and Korean (`ko`), although the game itself is not translated into them yet. To add one, copy `en.csv` to a file named with the language code (for example `ko.csv`) and translate the texts. Partial translations are fine: any line you have not translated yet shows up in English.

Accepted changes go into the next mod update, and contributors are thanked in the update notes.

## 如何参与（简体中文）

1. 打开对应语言的文件（`zh.csv` 是简体中文）。
2. 每行格式为 `键,"文本"`。只修改引号里的文本，不要改键名、引号和行的顺序。
3. `{0}`、`{name}` 这类占位符请保持原样。
4. 以 `#` 开头的行是注释，可以忽略（包括“不要编辑以下内容”的提示，那是给我自己的工具看的）。
5. 提交 PR。小一点的 PR（一个角色、一段剧情）更容易审核。

也欢迎新增语言：游戏菜单里还有意大利语 `it` 和韩语 `ko`，不过游戏本身还没有这两种语言的翻译。复制 `en.csv`，改名为对应代码（例如 `ko.csv`）再翻译即可，翻译一部分也可以，没翻的行会显示英文。

被采纳的修改会加入下一次模组更新，并在更新说明里致谢。
