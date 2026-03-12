1. 生成出的 PDF 在使用 Microsoft Edge 浏览时会出现字体重影错误，这是 Chromium 内核渲染引擎的局限性导致的。请尽量使用 Adobe Acrobat 或其他软件打开 PDF 文件。

    <img width="628" height="318" alt="屏幕截图 2026-03-11 170547" src="https://github.com/user-attachments/assets/fa8d3640-878d-48e5-a5c3-7006c86deaa8" />

2. 如果排版导致浮动体（图片、表格等）被恰巧插入到引用产生的超链接中，则整个浮动体都会变成可被点击的超链接（见图）。如果出现这种情况，可以尝试调整浮动体位置。

    <img width="50%" alt="屏幕截图 2026-03-11 163141" src="https://github.com/user-attachments/assets/f6107dc3-b1e6-443b-b45a-c156dbe088bc" />

3. 本模板与下列包不兼容，请勿使用下列宏包。

    - `arydshln`：会导致部分页面表格竖线存在部分空缺的情况。
