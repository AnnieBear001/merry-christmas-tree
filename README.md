# 挂满盲盒的圣诞树

一棵可以用手势玩、点开挂饰拆盲盒的发光粒子圣诞树。

- 线上地址：<https://merry.anniebear.xyz>
- 仓库：<https://github.com/AnnieBear001/merry-christmas-tree>

## 部署

这个仓库只包含构建好的单文件页面：

- `index.html` — 由本地 `build.mjs` 生成，照片、音乐、粒子引擎都已内嵌
- `vercel.json` — Vercel 静态托管配置
- `robots.txt` — 不进入搜索引擎索引，链接分享不受影响

更新页面时，在本地项目根目录重新运行：

```bash
node build.mjs
cp 圣诞树.html site/index.html
```

然后提交并推送 `site/index.html`，Vercel 会自动重新部署。

## 交互

- 点挂饰：拆一句圣诞老人的祝福盲盒
- 点树顶星星：查看藏起来的祝福 / 愿望（可自己写、可配照片）
- 右上角「手势」：摄像头手势模式；右上角「音乐」：随时开关
- 右上角「换树」：三种树样式；「重播」：从头再看
