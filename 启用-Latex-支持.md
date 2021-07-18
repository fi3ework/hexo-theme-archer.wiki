事实上对 Latex 的支持是 Hexo 的一项功能，与 Archer 主题无关。

## 使用 hexo-math 渲染 LaTeX

[hexo-math](https://github.com/hexojs/hexo-math) 通过 Hexo 的[标签插件](https://hexo.io/zh-cn/docs/tag-plugins.html)功能，实现在博客中嵌入 KaTeX 或 MathJax。渲染操作在服务端完成，而无需在客户端单独引入这些 JavaScript 库。

为了引入 hexo-math，您需要确保您使用的 **Hexo 版本不小于 5.0**。

在 Hexo 根目录执行：

``` bash
npm install hexo-math --save
```

作为最小实现，您可以在任意文章中插入以下内容查看是否渲染成功：

``` markdown
{% mathjax %}
\frac{1}{x^2-1}
{% endmathjax %}
```

包括 CSS 在内的更多配置，可以参考其[官方介绍](https://github.com/hexojs/hexo-math#global-options)的内容。

## 其它参考文章

您也可以参照这两篇文章来开启对 Latex 的支持：

1. [Make Hexo Support Math Again](https://nathaniel.blog/tutorials/make-hexo-support-math-again/)
2. [如何处理Hexo和MathJax的兼容问题](http://2wildkids.com/2016/10/06/%E5%A6%82%E4%BD%95%E5%A4%84%E7%90%86Hexo%E5%92%8CMathJax%E7%9A%84%E5%85%BC%E5%AE%B9%E9%97%AE%E9%A2%98/#%E5%B0%8F%E7%BB%93)