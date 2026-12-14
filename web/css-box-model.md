# Web：CSS 盒模型，width 到底算什么

```css
.box {
  width: 200px;
  padding: 20px;
  border: 5px solid black;
  /* 默认 content-box：总宽 = 200 + 40 + 10 = 250px */
  box-sizing: border-box; /* 改成这样：总宽就是 200px */
}
```

- 默认 `content-box`：`width` 只算内容，padding 和 border 往外加。
- `box-sizing: border-box`：`width` 包含 padding 和 border，布局好算得多。
- 习惯做法：全局 `* { box-sizing: border-box; }`，省掉一堆换算。
- `margin` 永远不算在 width 里，相邻元素的 margin 还会合并（塌陷）。
