# Web：HTML 语义化标签，别全用 div

```html
<header>页头：logo、导航</header>
<nav>导航栏</nav>
<main>
  <article>一篇文章（能独立存在的内容）</article>
  <aside>侧边栏：相关链接、广告</aside>
</main>
<footer>页脚：版权、联系方式</footer>
```

- 语义化标签对 SEO 和无障碍（读屏软件）都有好处。
- `article` 是能独立成篇的内容，`section` 是一组相关内容，别混用。
- 表单用 `label` 关联 `input`，点文字就能聚焦输入框。
