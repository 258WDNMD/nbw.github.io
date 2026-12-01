# NBGaming · 英雄联盟 BP 助手

多人联机 BP 工具，打开即用。基于 26.23 版本 Emerald+ 排位数据实时推荐英雄。

## 直接部署到 GitHub Pages（3 步）

1. 在 GitHub 新建一个仓库，例如 `nbgaming-bp`（Public）。
2. 把本目录的 **`index.html`** 和 **`.nojekyll`** 上传到仓库根目录。
3. 仓库 **Settings → Pages → Build and deployment**：
   - Source 选 `Deploy from a branch`
   - Branch 选 `main`，目录选 `/ (root)`，保存。

等 1 分钟左右，访问 `https://你的用户名.github.io/nbgaming-bp/` 即可。

> 页面是单文件，数据全部内嵌，不需要构建、不需要服务器。

## 修改内容后重新构建

```bash
python data/pack.py          # 一次生成 dist/index.html + 根目录 index.html（两份完全一致）
```

数据来自两个源（26.23 版本，Emerald+ 单双排）：

| 数据 | 来源 | 说明 |
|---|---|---|
| 英雄强度 / 分路胜率 / 对位克制 | ggez.gg | 每英雄每分路约 50 条同分路对位 |
| 同队双人组合 | ggez.gg + op.gg | ggez 每英雄 8 条，op.gg 每英雄约 40 条且带位置，合并后覆盖全 5 个位置 |

要换版本：

```bash
python data/crawl.py main        # 重新抓取英雄页与对位数据
python data/crawl_synergy.py     # 重新抓取 op.gg 的组合数据（约 10 分钟）
python data/build.py             # 合并数据集
python data/pack.py
```

`data/crawl_synergy.py` 支持断点续抓：已经下过的页面会直接复用 `data/raw/opgg_syn/` 里的缓存。
只想验证解析规则时用 `python data/reparse_syn.py`，它不联网，只重新解析本地缓存。

## 联机是怎么工作的

GitHub Pages 只能放静态文件，没有后端。所以联机没有走服务器，而是：

- **房主**创建房间时，浏览器会注册一个房间 ID（`nbgaming-bp-<代码>`）到 PeerJS 公共信令服务器（免费、无需账号）；
- **其他人**用 6 位代码连到房主，之后双方通过 WebRTC 直连传数据；
- 房主的浏览器就是唯一的权威状态，每次 Ban/Pick 由房主广播给所有加入者。

这意味着：

- 房主必须**保持页面开着**，关掉房间就解散了；
- 跨网络大多能直连，少数严格 NAT / 公司防火墙环境可能连不上（页面会给出提示）；
- 房间代码是 6 位，全球共用一个信令池，重复时页面会自动换一个。

如果只需要自己看，大厅底部有「先单人试用，不联机」，完全离线也能用。


## 遇到「创建房间」没反应怎么办

页面已把 PeerJS **内嵌**进 HTML，不再从 CDN 下载，所以不需要外网也能打开。建房时只有一件事依赖网络：连接公共信令服务器（`0.peerjs.com`）拿到房间号。

- 按钮下方会显示当前步骤（连接服务器 / 重试 / 与房主建立连接），不会无提示地卡住；
- 超过 12 秒没响应会自动重试一次，仍失败则给出明确提示；
- 常见的失败原因是网络屏蔽了 WebRTC 信令或 UDP。**换手机热点**通常最有效；
- 内网/公司网络下，P2P 打洞可能失败，双方都连不上时属于网络环境限制。

页面已内置国内可用的 STUN 服务器（miwifi / bilibili / hitv），提高跨网络直连成功率。

## 推荐算法

```
总分 = 100 × Σ(权重ᵢ × 因子ᵢ) / Σ权重ᵢ
```

四个因子：版本强度、对位克制、阵容协同、阵容补足。

关键设计：**没有数据的因子不参与加权**（否则空盘时所有英雄都会被一个固定值拖到同一个分数）。

数据规模：173 位英雄、9,151 条同分路对位胜率、1,555 条双人组合胜率，均来自真实对局。
跨分路克制和阵容短板（前排/控制/伤害类型）由英雄技能文本与定位标签推导，属于推断，非官方统计。

## 目录

```
index.html                 ← 部署用（单文件，已内嵌全部数据）
dist/index.html            ← 同一份构建产物
site/index.template.html   ← 源码模板
assets/nbgaming-logo.svg   ← 官方标志，可替换（页面内嵌了同样的图形）
assets/peerjs.min.js       ← 联机库，构建时内嵌进 HTML
data/crawl.py              ← 抓取英雄页（强度 / 对位 / 少量组合）
data/crawl_synergy.py      ← 抓取 op.gg 组合数据（支持断点续抓）
data/reparse_syn.py        ← 不联网，重新解析 op.gg 缓存
data/build.py              ← 合并数据集 → data/lol-data.json
data/pack.py               ← 注入模板 → dist/index.html + index.html（两份一致）
test/mp_server.py          ← 联机自测用的本地服务器
```

标志替换：把 `assets/nbgaming-logo.svg` 换成你们的正式文件后，同步替换 `site/index.template.html`
中两处 `<svg class="lmark">` 即可。
