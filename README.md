# S3 Gallery

一张海报，一个入口。持续维护的 S3 网站收藏画廊。

**线上入口：https://phoiex.github.io/s3-gallery/**

当前主表是 [`data/sites.json`](data/sites.json)，沿用 Uxie 的 L 编号。画廊共收录 **87 个网站，分为 10 种风格**。四期来源及编号见 [SOURCE_LIST.md](SOURCE_LIST.md)。

- [写实沉浸式场景](https://phoiex.github.io/s3-gallery/?style=%E5%86%99%E5%AE%9E%E6%B2%89%E6%B5%B8%E5%BC%8F%E5%9C%BA%E6%99%AF#collection) 收录 12 个网站，分为[山湖与舟影](https://phoiex.github.io/s3-gallery/?style=%E5%86%99%E5%AE%9E%E6%B2%89%E6%B5%B8%E5%BC%8F%E5%9C%BA%E6%99%AF&substyle=%E5%B1%B1%E6%B9%96%E4%B8%8E%E8%88%9F%E5%BD%B1#collection)、[冰川与峡湾](https://phoiex.github.io/s3-gallery/?style=%E5%86%99%E5%AE%9E%E6%B2%89%E6%B5%B8%E5%BC%8F%E5%9C%BA%E6%99%AF&substyle=%E5%86%B0%E5%B7%9D%E4%B8%8E%E5%B3%A1%E6%B9%BE#collection)、[暮光与夜色](https://phoiex.github.io/s3-gallery/?style=%E5%86%99%E5%AE%9E%E6%B2%89%E6%B5%B8%E5%BC%8F%E5%9C%BA%E6%99%AF&substyle=%E6%9A%AE%E5%85%89%E4%B8%8E%E5%A4%9C%E8%89%B2#collection)，每类 4 个。
- [场景与叙事](https://phoiex.github.io/s3-gallery/?style=场景与叙事#collection) 收录 36 个网站，分为 8 个二级分类。

## 本地打开

无构建步骤，无运行依赖。使用 Node.js 20+：

```sh
npm start
```

然后打开 http://127.0.0.1:8793 。不要双击 HTML 用 `file://` 打开：浏览器会限制读取 JSON。

## 更新收藏

1. 以 Uxie 最新确认或仓库维护者审核通过的 S3 清单为准，在 `data/sites.json` 添加或修改记录，保留原有 L 编号。`category` 取 `play`、`interact` 或 `visual`。新增记录时填写 `style`（中文风格名），优先复用已有风格。一级风格按顶层 `styles` 顺序展示。设有二级分类的风格（如“场景与叙事”）需为组内每个站点填写 `substyle`。二级分类按顶层 `substyles` 中对应风格的顺序展示，新增分类时同步补充名称。选择分类后可以复制地址分享，搜索可匹配两级名称和原分类标签。
2. 打开原站确认现状，再按其风格生成一张原创 2:3 海报。当前海报通过 Cindy 的 ChatGPT 订阅生图通道（`provider_id: openai`，`model_id: openai/gpt-image-2`）生成。
3. 将优化后的 WebP 放入 `assets/posters/`，文件名沿用 `L编号-网站名.webp`。填写 `poster` 与描述画面的 `posterAlt`。建议尺寸 768×1152；单张控制在 900 KB 内。
4. 更新 `updated`、本清单与 `SOURCE_LIST.md`；在 `index.html` 的 `<noscript>` 链接列表中同步新增网站。修改收藏范围时更新页面分享描述。
5. 运行 `npm run check`。浏览器检查手机/桌面、筛选/搜索、海报与清单视图、明暗外观、每个原站跳转。详情见 [MAINTENANCE.md](MAINTENANCE.md)。
6. 提交并推送 `main`。GitHub Pages 从 `main` 根目录自动发布，无需手动构建。
7. 等 Pages 构建成功，用线上 URL 验证新内容，再在原 Cindy 群分享入口并按最新消息要求提醒相关成员。

界面网站总数、搜索范围与更新时间由 JSON 自动读取。海报视图/清单视图及明暗外观保存在浏览器本地。

## 版权与关系

这是独立收藏入口。海报为原创 AI 视觉演绎，不代表原站官方宣传。各网站名称、内容与原站作品归各自作者所有。
