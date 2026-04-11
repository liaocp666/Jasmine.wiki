# 🎨 Jasmine 主题设置手册

## 🛠️ 第一步：基础设置（全局设置）

进入 Typecho 后台 -> 外观 -> 设置外观

**1. Logo**

```
    设置方法：在这里粘贴你 Logo 图片的地址。

    小建议：建议使用透明背景的图片，这样无论背景怎么变，Logo 看起来都很高级。
```

**2. 顶部导航栏管理**

```
    显示分类数量：在大屏幕上，你想在顶部显示的分类数量

    避坑指南：不要设置太多（比如超过 10 个），否则导航栏会“挤到第二行”，非常影响美观。

    如何排序：去后台的 [管理 -> 分类] 页面，用鼠标上下拖动分类，首页的顺序就会跟着变。
```

**3. 自定义代码（高级进阶）**

```
    Head 代码：主要用来放“网站验证”或“自定义样式”。

    Footer 代码：这里通常用来放JS或备案号。
```

## 📝 第二步：文章美化（发布文章时设置）

在写文章页面的下方，找到 **[自定义字段]** 区域

**1. 首页置顶**

    如果选择是，文章在首页的第一页中置顶显示。

**2. 文章类型**

    标准：默认文章样式，建议正常文章使用此类型。

    说说：短状态、吐槽、随笔？类似 QQ 聊天消息样式。

**3. 封面图（缩略图）**

    操作：粘贴一张图片的链接。

    小建议：图片尺寸最好接近 200 x 130，这样展示出来的效果最好。

## 📄 第三步：侧边栏图标（页面特殊设置）

在写页面的下方，找到 [自定义字段] 区域

    怎么开启：把“在左侧显示”勾选为“是”。

    怎么选图标：

        打开图标库 [Tabler Icons](https://tabler.io/icons)。

        搜到喜欢的图标（比如搜 home 是房子，搜 user 是小人）。

        把图标对应的icon名称(参考下方图片选择icon名称)，填进“左侧显示内容”框里。

    顺序怎么换：去后台 管理 -> 独立页面，像排队一样上下拖动，左侧图标的顺序就会实时更新。

![示例](https://private-user-images.githubusercontent.com/27202776/444605700-0152d249-1026-4bb1-b4cf-42d9c19bb572.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NzU4ODczNTgsIm5iZiI6MTc3NTg4NzA1OCwicGF0aCI6Ii8yNzIwMjc3Ni80NDQ2MDU3MDAtMDE1MmQyNDktMTAyNi00YmIxLWI0Y2YtNDJkOWMxOWJiNTcyLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNjA0MTElMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjYwNDExVDA1NTczOFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTVkMTI4ZjgxMzVjZTM4YzI0YmRhMGRhNzFhMzdkN2VhZjQyNzZmOTZjNDQxMTc0YTMwMWQ3MDM5MzYyNzY4MzgmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JnJlc3BvbnNlLWNvbnRlbnQtdHlwZT1pbWFnZSUyRnBuZyJ9.t2Ufvetn1_EM9j0lI3LYSq-KS9inEtI6A-e70tkxWHw)