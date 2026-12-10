---
dg-publish: true
---
[[-markdown]] [[-html]]

包含 `display: flex` 的容器代码本身就已经实现了**强制横向并列**（`flex` 布局默认的方向就是水平排布）。

  

直接复制以下代码放入 Bear Blog 编辑器即可：

  

HTML

```
<div style="display: flex; justify-content: center; align-items: center; gap: 4%;">
  <img src="https://leron-image-1315578930.cos.ap-guangzhou.myqcloud.com/img/2026%E5%B9%B49%E6%9C%884%E6%97%A5%2022.jpg" style="width: 43%; height: auto;" />
  <img src="https://leron-image-1315578930.cos.ap-guangzhou.myqcloud.com/img/2026%E5%B9%B49%E6%9C%884%E6%97%A5%2011.png" style="width: 43%; height: auto;" />
</div>
```

- **`display: flex`**：强制把两张图片锁在同一行进行横向并列。
    
      
    
- **`gap: 4%`**：设置两图之间的固定空隙（43% + 43% + 4% = 90%，不会溢出换行）。
    
      
    
- **`align-items: center`**：若两张图片高度不一致，可确保它们在垂直方向上居中对齐。