# 🎄 Christmas Tree v17.6

一个**单文件、零依赖**的 3D 圣诞树网页动画。双击 `index.html` 就能看，也能直接丢到 GitHub Pages 上。

## 效果

- 3D 点云圣诞树（1100+ 针叶粒子，自动旋转）
- 170 颗随机闪烁的彩灯
- 顶部金色五角星（呼吸光晕）
- 漫天飘雪（自动适配屏幕大小）
- 点击任意位置**放烟花**，双击**暂停/继续旋转**
- 拖动可 360° 旋转、上下俯仰
- 手机端自适应（竖屏满屏）

## 文件

```
christmas-tree-v17.6/
└── index.html      ← 全部代码都在这一个文件里（11 KB）
```

## 本地打开

双击 `index.html` 即可（推荐 Chrome / Edge）。

## 部署到 GitHub Pages（不用装 Git）

1. 打开 https://github.com/new
2. **Repository name** 填 `christmas-tree`
3. 选 **Public** → 点 **Create repository**
4. 点 **uploading an existing file**
5. 把 `index.html` 拖进去 → 点 **Commit changes**
6. 进仓库 **Settings → Pages**
7. **Source** 选 `Deploy from a branch`，**Branch** 选 `main` + `/ (root)` → **Save**
8. 等 1–2 分钟，访问：
   ```
   https://你的用户名.github.io/christmas-tree/
   ```

## 部署到 GitHub Pages（命令行）

```bash
git init
git add index.html
git commit -m "feat: christmas tree v17.6"
git branch -M main
git remote add origin https://github.com/你的用户名/christmas-tree.git
git push -u origin main
```

然后同上面的 Settings → Pages 步骤。

## 自定义

| 想改什么 | 改哪里 | 当前值 |
|---|---|---|
| 树的整体高度 | `var TREE_H` | 430 |
| 树的底部半径 | `var TREE_R` | 172 |
| 针叶粒子数量 | `var LAYERS` | 1150 |
| 彩灯数量 | `for (var j = 0; j < 170; j++)` | 170 |
| 自动旋转速度 | `rotY += dt * 0.42` | 0.42 |
| 标题文字 | `<div id="title">` | Merry Christmas |
| 雪花数量 | `buildSnow()` 里的 `n` | 按屏幕面积 |
| 彩灯颜色 | `LIGHT_COLORS` 数组 | 6 种 |

## 说明

这个版本是按「v17.6 风格」独立实现的原生 Canvas 版本，**不依赖 Three.js 等任何库**，所以：
- 文件只有 11 KB，加载飞快
- 离线可用（断网也能开）
- 拷到 U 盘、发微信都能直接打开

如果你有某个特定来源的 `christmas-tree-v17.6` 源码，把代码发我，我可以照它改。
