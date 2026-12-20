# 食品产品卡 · Food Product Cards

一款三明治，从外面看只是一块面包。切开看，番茄切多厚、罗勒放在哪一层，都会改变第一口的味道。

我做了一个小工具，把整品图、配料拆层、卖点、口感和产品策略放到同一页，还能顺手排出一张菜单。输出是一个可离线翻页、也能打印的 HTML 文件。

<img src="docs/product.png" alt="虚构的罗勒番茄佛卡夏产品卡。左边为整品，中间标出面包、罗勒、番茄和奶酪，右边说明卖点、口感与策略。" width="100%">

这页使用虚构的周末面包房菜单和原创示意图。你可以换成自己的产品照片、拆层图与文案。

## 一分钟试一张

准备 Python 3.9 或以上版本。渲染器只用标准库。

```sh
git clone https://github.com/louiseboo/food-product-cards.git
cd food-product-cards
python3 skills/food-product-cards/scripts/render.py examples/demo.json demo.html
```

用浏览器打开 `demo.html`，先看菜单，再按右方向键翻到产品卡。图片嵌在文件内，离线也能看。打印时打开背景图形并使用 CSS 页面尺寸。

## 换成自己的食物

1. 复制 [demo.json](examples/demo.json)，修改产品名、卖点、风味口感和策略。
2. 为 `photo` 选一张产品原图，`diagram` 放拆层图。调整 `labels` 中的百分比，让文字与每层配料对齐。
3. 想换页眉，可以写 `brand`，或用 `logo` 指向一张有权使用的本地图片。默认页眉为 *Food Notes*。

饮品可以在同一个杯子里展示左半实拍、右半剖面。渲染器负责排版，制作拆层或剖面图需要另备素材。请只使用可信的本地文件。

[字段说明](skills/food-product-cards/references/input.md) · [食品拆层](skills/food-product-cards/references/diagrams.md) · [饮品剖面](skills/food-product-cards/references/beverages.md)

<details>
<summary>安装为 Codex 技能</summary>

在仓库根目录执行以下命令。如果已有同名技能，命令会保留原目录。

```sh
mkdir -p "$HOME/.codex/skills"
test -e "$HOME/.codex/skills/food-product-cards" || cp -R skills/food-product-cards "$HOME/.codex/skills/"
```

在新会话里调用 `$food-product-cards`，提供确认过的文案和图片。[查看工作规则](skills/food-product-cards/SKILL.md)

</details>

## 验证

```sh
python3 -m unittest discover -s tests -v
```

测试覆盖离线图片、转义、菜单排序、输入校验、饮品布局和自定义页眉。拆层是否与实物一致，请对照原图检查。

想再往前看一步，看看罗勒和番茄最初长什么样？去 [食趣园 FlavorFlora](https://louiseboo.github.io/FlavorFlora/)。
