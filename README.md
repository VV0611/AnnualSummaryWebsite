# 年度总结模板 · Year Review Template

一个韩系手账风的年度总结网站模板。文件夹式目录，点开每一封信是一页。

**一个 `index.html`，没有依赖，不用 build，不连服务器。**

![预览](preview.png)

![](https://img.shields.io/badge/license-MIT-blue) ![](https://img.shields.io/badge/dependencies-none-green)

---

## 它有什么

| 页面 | 内容 |
|---|---|
| 总览 | 数字卡片 + 「今年的几个第一次」 |
| 工作 | 角色卡片 + 地点清单 + 全年时间轴 |
| 收入 | 总额大标题 + **月度堆叠柱状图**（可 hover） + 表格 |
| 学业 & 比赛 | 成绩卡片 + 比赛清单 |
| 作品 | 已上线 / 进行中 |
| 生活 | 拍立得相框，**可上传照片 + 写感想，自动存** |
| 日记 | 横线稿纸，**写完存起来，可下载成 .txt** |
| 目标 | 按年分组，**可打勾、可增删**，有进度条 |
| 照片 | 照片墙，**可上传**，可加说明 |

全部**存在你自己的浏览器里**，不上传到任何地方。

---

## 怎么用

### 1. 拿到手

```bash
git clone https://github.com/<你的名字>/year-review-template.git
cd year-review-template
```

或者直接在 GitHub 按 **Use this template** / **Fork**。

### 2. 本地打开看看

直接双击 `index.html` 就行。

### 3. 改成你自己的

全部在 `index.html` 一个档里。用编辑器搜这些关键字：

| 要改什么 | 搜这个 | 在哪 |
|---|---|---|
| 目录有哪几页、封口标签、颜色 | `const FOLDERS` | `<script>` 里 |
| 工作时间轴 | `const EVENTS` | 同上 |
| 每月收入（图表数据） | `const MONTHS` | 同上 |
| 图表三条的名字和颜色 | `const SERIES` | 同上 |
| 图表 Y 轴上限 | `const MAXY` | 同上 |
| 生活页那几件事 | `const LIFE_SEED` | 同上 |
| 预设的年度目标 | `const SEED` | 同上 |
| 每一页的文字 | `<div class="view" id="v-xxx">` | `<body>` 里 |
| 配色 | `:root{` | `<style>` 里 |

每个数据常量上面都写了格式说明，照着改就好。

### 4. 上线

**Netlify：** 开 https://app.netlify.com/drop，把文件夹拖进去。

**GitHub Pages：** push 之后 Settings → Pages → Source 选 `main` / `root`，网址是 `https://<你的名字>.github.io/<repo名>/`

---

## 配色

改 `<style>` 开头的 `:root{ }` 就好：

```css
--pink:#E7A3B5;    /* 主色 */
--blue:#9EBCDC;    /* 副色 */
--pinks:#F8DEE5;   /* 浅粉，信封封口 */
--blues:#DEEAF5;   /* 浅蓝，信封封口 */
--butter:#F3E1BC;  /* 奶黄 */
--lilac:#CFC3E0;   /* 淡紫 */
--mint:#BFD8CE;    /* 薄荷 */
--deep:#A95E74;    /* 标题深色 */
```

文件夹用哪个颜色，在 `FOLDERS` 每一行最后一个值改。

> 图表那三个颜色（`SERIES` 里的 `#C4607E` `#5080B8` `#C9983F`）是验过**色盲可分辨**的，要换记得自己检查对比度。

---

## 数据存在哪

| 内容 | 存在哪 |
|---|---|
| 目标、日记、生活感想 | `localStorage` |
| 照片 | `IndexedDB` |

**所以：**

- ✅ 关掉浏览器再开，东西还在
- ⚠️ 换电脑 / 换浏览器 / 清缓存 → **没了**
- ⚠️ 别人打开你的网址，看到的是**他自己的空白版本**（日记是私人的，这是好事）

**日记记得按「下载整本日记」备份。**

### 清空重来

浏览器 Console（F12）贴这两行再刷新：

```js
localStorage.clear();
indexedDB.deleteDatabase("yearreview");
```

---

## 字体

标题用 Google Fonts 的 **Playfair Display**。载不到会自动退回系统衬线体，不影响使用。

要换字体改 `<head>` 里那行 `<link>`，和 `:root` 下面的 `.dp` / `.script` 两个 class。

---

## 浏览器支持

Chrome / Edge / Safari / Firefox 近几年的版本都可以。需要 `localStorage` 和 `IndexedDB`，无痕模式下照片可能存不住。

---

## License

MIT —— 随便用，改了也不用告诉我。做好了的话，欢迎回来贴个链接 ✦
