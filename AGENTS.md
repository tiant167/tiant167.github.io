# AGENTS.md

这个文件给在本仓库里改动的代理看。Cursor 开工时会读它。

这是 Haotian 的个人博客，[tiant167.github.io](https://tiant167.github.io)。Jekyll，主题是 remote theme `sylhare/Type-on-Strap`。默认分支和 GitHub Pages 发布分支都是 `master`（从仓库根目录、legacy 方式发布）。没有 CI。

`CLAUDE.md` 是给 Claude Code 的旧说明。两边不一致时，以这个文件为准。

## 内容放哪

- 文章：`_posts/YYYY-MM-DD-标题.md`。front matter 至少要有 `layout: post`、`title`、`date`。`date` 带 `+0800`，例如 `2026-08-23 17:23:28 +0800`。
- 静态页：`pages/`。
- 书架：`_data/books.json`。按 `reading.date` 从新到旧。首页「最近读过」只取前 8 本（`_layouts/home.liquid`），所以顺序就是展示顺序。
- 封面：`assets/img/books/{豆瓣 subject id}.jpg`，`reading.cover` 指向 `/assets/img/books/{id}.jpg`。
- 书架页：`pages/books.html`，布局 `_layouts/bookshelf.liquid`，样式 `_sass/layouts/_bookshelf.scss`。
- 首页旅行卡片：`_data/home_tours.yml`。地图和全部地点在 `pages/tours.md` 引入的 `_includes/map.html`。

用户说「今天」时，按 Asia/Shanghai 的日期写。不要代写用户没说过的读后感、评分或评论。文章和笔记保持用户自己的口气。

## 往书架加一本书

插到它该在的日期位置。新读完的放在数组最前。只改这一条，不要为了排版重写整个 `books.json`。

字段照抄相邻条目。和阅读记录有关的是：

- `reading.slug`：豆瓣 subject id，和 `id` 相同
- `reading.date`：`YYYY-MM-DD`
- `reading.cover`：上面的本地封面路径
- `reading.note`：读后感，Markdown。没有就留 `""`
- `reading.user_rating`：5 分制。用户没给就留 `0`，页面上不会显示
- `reading.source` / `source_title`：有完整文章时再填文章路径和标题，否则留 `""`

同名书有多个版本时，用书名完全一致、豆瓣评价人数最多的那一版，并在回复里写明出版社和出版年，方便用户纠正。豆瓣有时把印次写进「译者」，那不是译者，`translator` 留空。

封面从豆瓣图床下载时要带 `Referer: https://book.douban.com/`，否则会 418。存成 JPEG，文件名用 subject id。

## 本地预览

平时：

```bash
bundle exec jekyll serve
```

`Gemfile.lock` 锁的是 Bundler 1.17.2，在 Ruby 3 上会失败。这时不要改 lockfile。装好 `jekyll` 4.2、`jekyll-paginate`、`jekyll-feed`、`jekyll-seo-tag`、`webrick` 之后：

```bash
JEKYLL_NO_BUNDLER_REQUIRE=1 jekyll serve
```

改了页面上能看见的内容，就在浏览器里点开首页和对应页面，确认链接、封面和文案。这个文件和 `CLAUDE.md` 已从站点构建里排除，不要给它们加会变成公开页面的 front matter。
