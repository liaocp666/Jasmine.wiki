欢迎来到 Jasmine 主题文档！

## 主题安装

### 环境

* Typecho 1.2+
* PHP 7.2+
* MySQL

### 安装

1. 下载主题压缩包 [jasmine.zip](https://github.com/liaocp666/Jasmine/releases/latest/download/jasmine.zip)
2. 解压下载文件，并将文件夹重命名为 `jasmine`
3. 上传至 `usr/themes/` 目录下
4. 启用此主题

### 更新

1. 在主题选项中，点击创建备份，可备份现有主题选项（**可选**）
2. 参考[安装](#安装)

## 主题选项

### 站点 LOGO 地址

填入图片地址，如果填入，则显示在左侧边栏上。

### 左边栏菜单

**字段说明**

| 字段名 | 作用 | 备注                                                          |
|----|----|-------------------------------------------------------------|
| name | 名称 | 鼠标悬停，显示的名称                                                  |
| icon | 图标字体 | 使用 [Bootstrap Icons](https://icons.getbootstrap.com/) 图标字体库 |
| url | 链接 | 点击跳转的链接                                                     |
| newTab | 新窗口打开 | true/false                                                  |

**示例**

```json
[
  {
    "name": "首页",
    "icon": "bi bi-house-door-fill",
    "url": "http://localhost/typecho/",
    "newTab": false
  },
  {
    "name": "归档",
    "icon": "bi bi-archive-fill",
    "url": "/",
    "newTab": false
  },
  {
    "name": "标签",
    "icon": "bi bi-tags-fill",
    "url": "/",
    "newTab": false
  },
  {
    "name": "随机",
    "icon": "bi bi-cursor-fill",
    "url": "/",
    "newTab": false
  }
]
```

### 中间头部菜单

填入分类 ID ，使用两个竖杠分隔，例如：3 || 4 || 2。

### 说说分类

选定一个分类用作说说功能，文章内容将用对话框方式呈现。

### 置顶文章

填入文章 ID ，使用两个竖杠分隔，例如：243 || 189 ||  154 || 228。

### 作者介绍

使用简短的话，介绍下自己。填入后。将显示在右侧边栏作者信息区域。

### 建站日期

使用横杠分割年月日，例如：2008-08-08 。

### ICP 备案号

网站备案号。

### 自定义样式

填入 css 代码，不需要添加 &lt;style&gt; 标签。

### 自定义脚本

填入 js 代码，不需要添加 &lt;script&gt; 标签。

## 常见问题

### 随机文章

新建独立页面，模板选择`随机文章`。

### 头像

使用个人资料的电子邮箱生成头像。如果此处填的是 QQ 邮箱，那么优先显示个人头像