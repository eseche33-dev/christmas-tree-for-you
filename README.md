# 至还未见面的你 · 星光圣诞树

一棵可以用鼠标转动、滚轮缩放、按住就会洒出星光的圣诞树，配两首轮播背景音乐和「回忆相册」悬浮相框。
改造自 [nobody-r/christmas-tree](https://github.com/nobody-r/christmas-tree)。

![preview](preview.png)

## 怎么运行

**必须用本地 HTTP 服务打开**，直接双击 `index.html` 会因为 ES Module 的跨域限制白屏。

- Windows：双击 `start.bat`（需已安装 Python 3）
- 任意系统：

```bash
python -m http.server 8080
```

然后访问 http://localhost:8080 。

## 页面功能

- 星光粒子圣诞树：拖动旋转、滚轮缩放、按住鼠标让星光绽放
- 回忆相册：上传的照片存在本机 IndexedDB，不上传服务器；照片会出现在树周围的悬浮相框里
- 背景音乐：双曲目自动轮播（晴る - ヨルシカ → Christmas by Ikson）
- 没有：引导页、倒计时、提示条、摄像头手势识别、状态标签、设置面板

## 相比原版改了什么

改动集中在 `assets/index-CZPyPNXc.js` 与 `index.html`：

1. 去掉开场引导页（整屏封面）
2. 去掉底部提示胶囊「拖动旋转 · 滚轮缩放 · 按住鼠标…」
3. 去掉顶部倒计时
4. 彻底去掉摄像头手势：`getUserMedia` 永不被调用，手机打开不弹权限
5. 去掉右上「圣诞树模式」状态标签
6. 去掉设置按钮与整个设置面板，粒子数量与配色因此固定不可调
7. 标题去掉英文小字，副标题改为「至还未见面的你」
8. 音乐改为双曲目轮播，并移除从未使用的字体引用
9. 瘦身：删除 `mediapipe/`（16.4 MB 手势模型，永远不会被请求）与调试备份，整包 34.7 MB → 12.0 MB

## 目录结构

```
.
├─ index.html                 页面入口
├─ start.bat                  Windows 一键起本地服务
├─ assets/
│  ├─ index-CZPyPNXc.js       全部页面逻辑（Vite 打包产物）
│  └─ index-BeE7YxDE.css      样式
├─ audio/
│  ├─ haru-yorushika.mp3      第一首：晴る - ヨルシカ
│  └─ christmas-by-ikson.mp3  第二首：Christmas by Ikson
└─ preview.png                预览图
```

## 换音乐 / 改文案

音乐播放列表在 `assets/index-CZPyPNXc.js` 顶部的 `__TRK` 常量：

```js
const __TRK = [
  { src: "audio/haru-yorushika.mp3",     name: "晴る - ヨルシカ" },
  { src: "audio/christmas-by-ikson.mp3", name: "Christmas by Ikson" }
];
```

改 `src`（相对路径）和 `name`（显示名）即可，顺序就是播放顺序，播完自动接下一首。
文案搜索 `Merry Christmas`、`至还未见面的你`；星芒主色搜 `#ffd98a`；粒子上限 6000、礼盒与彩球各 220。

字体从 Google Fonts 在线加载（Playfair Display / Noto Serif SC），断网时回退系统衬线字体，其它功能不受影响。

## 版权

页面代码与视觉来自原作者仓库 [nobody-r/christmas-tree](https://github.com/nobody-r/christmas-tree)；
`Christmas by Ikson` 版权归 Ikson，`晴る` 版权归 ヨルシカ / 索尼。音乐仅供个人学习与私人使用，商用请替换为已授权素材。
