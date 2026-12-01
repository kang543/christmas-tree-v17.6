# christmas-tree-v17.6

纯代码绘制的圣诞树 · Pure-code Christmas tree

一页 HTML，零依赖、零素材。所有东西都是 Canvas 2D 实时算出来的，没有一张图片、没有一个字体文件。

## 在线预览

部署到 GitHub Pages 后访问：

```
https://kang543.github.io/christmas-tree-v17.6/
```

## 本地打开

直接双击 `index.html` 即可，不需要服务器。

## 效果

- 树从根部逐层生长，长完后亮灯、出顶星、浮出文字
- 104 颗彩灯沿螺旋灯串缠绕树身 5.2 圈，每颗独立相位闪烁
- 顶星 4 道旋转光芒 + 呼吸缩放
- 三层视差飘雪、背景星空、景深散景、树后呼吸光晕、暗角
- 点击 / 触摸屏幕切换三套配色：金红、冰蓝、霓虹
- 桌面、手机竖屏自适应

## 技术要点

| 项目 | 做法 |
| --- | --- |
| 树体 | 三维圆锥表面采样，34 层 × 每层最多 26 条枝 × 每条 9 段针叶，约 9000 根针叶 |
| 立体感 | 每条枝带 z 轴，按 z 从后往前排序绘制形成遮挡；朝阳面提亮、背阴面压暗 |
| 彩灯 | 参数化螺旋线，按弧长等距布灯，所以底部稀、顶部密 |
| 发光 | 预生成灯珠贴图，`globalCompositeOperation = 'lighter'` 叠加 |
| 性能 | 生长结束后树体渲染到离屏 Canvas 缓存，之后每帧只 `drawImage` |
| 依赖 | 无。没有 Three.js、没有 GSAP、没有图片素材 |

单文件约 24 KB。

## 部署（GitHub Pages）

1. 新建仓库 `christmas-tree-v17.6`
2. 推送到 `main`
3. Settings → Pages → Source 选 `Deploy from a branch` → `main` / `/ (root)`
4. 等一分钟，访问 `https://kang543.github.io/christmas-tree-v17.6/`

## License

MIT
