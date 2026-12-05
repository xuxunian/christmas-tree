# christmas-tree v17.6

一棵用 Canvas 粒子画出来的圣诞树，可以拖动旋转、滚轮缩放、点击树顶放飞星光。

## 页面

| 路径 | 说明 |
| --- | --- |
| [`index.html`](index.html) | 经典版：深蓝夜空 + 金色星光的绿色圣诞树 |
| [`pink.html`](pink.html) | 粉色版：粉色夜空 + 粉樱配色 |

两个页面右上角都带切换入口，可以互相跳转。

## 交互

- 拖动：旋转视角
- 滚轮 / 双指：缩放
- 点击树顶星星：放飞星光

## 本地预览

直接双击 `index.html`，或在目录内起一个静态服务：

```bash
python -m http.server 8000
```

然后访问 <http://localhost:8000>。

## 技术说明

- 纯静态，无构建、无依赖，单文件 HTML + Canvas
- 使用离屏 Canvas 预渲染发光精灵，避免逐帧 `shadowBlur`
- 适配 `prefers-reduced-motion`，支持移动端 `safe-area-inset`

## License

MIT