# PDF 拆分工具

Browser-based PDF splitter — split by page count, file size (binary-search accurate), or bookmarks/chapters. Visual thumbnail editor with click-to-split gaps. No uploads, runs entirely client-side via PDF.js + pdf-lib.

## 功能

| 拆分方式 | 说明 |
|---|---|
| 按页数拆分 | 每 N 页生成一个文件 |
| 按大小拆分 | 指定目标 MB 数，二分查找确保每块精确不超限 |
| 按章节拆分 | 读取 PDF 书签目录自动切分；无目录时按钮置灰 |
| 手动拆分 | 点击缩略图之间的竖线自由设置切分点 |

**其他特性**

- 右侧侧边栏实时展示所有分块，点击可跳转到对应缩略图位置
- 下载时文件名自动携带章节标题（如有）与页码范围
- 全程本地运行，文件不上传任何服务器

## 使用

直接用浏览器打开 `pdf-splitter.html`，无需安装任何依赖。

```
open pdf-splitter.html
```

拖入或点击选择 PDF 文件，选择拆分方式后点击 **下载拆分文件** 即可。

## 技术栈

- [PDF.js 3.11](https://mozilla.github.io/pdf.js/) — 渲染页面缩略图 / 读取书签目录
- [pdf-lib 1.17](https://pdf-lib.js.org/) — 生成拆分后的 PDF 文件

## 文件

```
pdf-splitter.html   # 主工具（单文件，开箱即用）
pdf-splitter-v01.html  # 早期版本（仅按页数拆分）
```
