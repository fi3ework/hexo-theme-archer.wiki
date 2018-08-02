## 第一步
在**hexo目录**下执行

```shell
hexo new page "about"
```

## 第二步
在hexo目录下`source/about/index.md`中添加字段`layout: about`（这个字段必须有且不可更改为其他），`title`字段修改为about页的标题（自行修改），正文为about页的内容（自行修改），例如：

```markdown
---
title: 这是自我介绍的题目
layout: about
---
这是一段自我介绍
```

## 第三步
在**主题配置文件**中添加以下字段，`enable`字段控制是否开启about，`image`字段内容为about页的banner图像地址，不填写则默认使用首页banner图像。

```yaml
about:
  enable: true
  image: '/intro/about-page.jpg'
```

about页的入口在首页的侧边栏中。