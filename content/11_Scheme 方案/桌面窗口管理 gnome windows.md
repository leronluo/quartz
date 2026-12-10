---
dg-publish: true
---
> 一个桌面下减少窗口数或者固定 tiling
> 
> 然后增加多个桌面，一个桌面作为一个工作区

这就是：

### ⭐ 官方推荐工作模型

GNOME design team 真的这么主张。

---

## 正确姿势是：

### 每个 workspace = 一个「上下文」

例如：

```
WS1  写代码（vscode + terminal）
WS2  查资料（browser）
WS3  文档/笔记（logseq）
WS4  娱乐（steam）
WS5  系统管理

```

---

而不是：

```
一个桌面：
10 个窗口 + tiling + alt-tab

```

## 为什么 GNOME + 轻 tiling = 最舒服？

你说：

> 每个桌面空间下布局一个 tiling

这是非常成熟的用法。

因为：

---

### GNOME 的最佳实践其实是：

```
Workspace 解决 “任务分离”
Tiling 解决 “当前任务内布局”

```

两者分工不同。

---

### 而不是：

```
Tiling 解决一切

```

（i3 的极端做法）

---

1, use virtual desktop

- to separate “scenario of operation.
- can Pin a certain window throughout desktops —meaning different scenario of operation can share windows.

2, on each desktop, open no more than 3 apps

- so when they are laid on the task bar, win+1,2,3 can easily reach them

3, don’t fix apps on the task bar

- because each time I will open different apps, and they will occupy win+1,2,3, meaning that the location of apps are not fixed by nature.
    - if I force them to fix, than next time when I open another app, it will occupy task bar other than win123, and thus not easily accessible.

concl.: By using virtual desktop to separate and group windows, the number of opened windows on task bar on each desktop is reduced, and thus the power/accessibility of the task bar(via win+123) is lifted.

so this is a combined method of using Virtual Desktop & Task Bar to get the fluency of windows browsing.