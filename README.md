# 给你开一间 3D 生日咖啡厅

给朋友的生日礼物，也可以是一间只为 TA 开门的店。进门先许个愿，吹灭桌上的蜡烛。接下来随便逛：从卡套里抽一张会反光的特典，摇颗扭蛋，拉开一卷合照，最后到信箱拆信。

**[进店逛逛](https://cesiqoo814-png.github.io/birthday-cafe-template/) · [用模板开自己的店](https://github.com/cesiqoo814-png/birthday-cafe-template/generate) · [逐项定制指南](docs/customization.md)**

![薄荷绿生日咖啡厅全景，中央是蛋糕桌，周围分布着可以点击的站点](docs/preview.jpg)

## 从教程过来的朋友，从这里开始

1. **先拿一份自己的。** 登录 GitHub，点上方「用模板开自己的店」，给它取个名字。只想在电脑上试试，也可以点仓库的 **Code → Download ZIP**，再解压。
2. **写一封只有你能写的信。** 打开 [content.js](content.js)，找到 `letter`。改收信人、正文和署名。一段话就够了。再把开头的 `name` 改成你平时喊对方的称呼。
3. **换一张照片看看。** 把竖版照片命名为 `hero.jpg`，替换 [photos](photos) 里同名的文件，进店看窗前相框。确认效果喜欢，再慢慢换其余照片。示意图和示例祝福都可以留着。
4. **把店址发给朋友。** 如果你用的是 GitHub，在自己的公开仓库点 **Settings → Pages**，选择 **Deploy from a branch → main → / (root) → Save**。等页面出现 **Visit site**，那个网址就是你的店址。只替换照片或编辑 `content.js` 可以直接发布。用命令行在本机预览的方法见下方。[GitHub Pages 官方说明](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## 我需要准备什么？

整间店有 **13 个预设照片位**。窗前相框与左墙横幅各一张，五张特典小卡，六张回忆胶卷。相机是留给进店的人现场玩的，不占这 13 张。

| 店里的位置 | 可以放什么 | 去哪儿改 |
| --- | --- | --- |
| 招牌、窗前相框、左墙横幅 | 寿星称呼、店名、营业日期；相框与横幅各一张竖图 | `name`、`cafe`、`date`；[hero.jpg](photos/hero.jpg)、[banner.jpg](photos/banner.jpg) |
| ① 蛋糕桌 · 许愿 | 许愿时说什么、蜡烛吹灭后出现哪句话 | `wish.line`、`wish.after` |
| ② 拍立得 | 现场拍照或从设备选图，显影后加贴纸；可换引导语和白边上的题字 | `angel.title`、`angel.caption` |
| ③ 特典小卡 | 五张竖图，每张配一句卡背文字。抽出来翻面，拖动能看镭射反光 | `card-01.jpg` 至 `card-05.jpg`、`cards` |
| ④ 扭蛋机 | 转出一颗扭蛋，刮开才看到奖券。每种券写一个图标、券名和祝愿 | `coupons` |
| ⑤ 回忆胶卷 | 六张照片，按相册顺序装入胶卷。每格的日期和故事都可以留空 | `film-01.jpg` 至 `film-06.jpg`、`film.frames` |
| ⑥ 留言墙 | 提前收集几位朋友的署名与留言，也可以替家里的宠物留一张 | `guestbook` |
| ⑦ 一封信 | 收信人、分段正文、署名；落款日期可留空 | `letter` |
| 逛完全店、背景音乐 | 最后一句祝福；音乐文件、音量与作者信息 | `finale`、`bgm` |

**[查看逐项定制指南](docs/customization.md)**，里面有图片比例、文件名对照、可以照着写的例子，以及怎样在手机上验收。

## 在自己电脑上先逛一遍

用终端打开解压后的文件夹，也就是能看见 `index.html` 和 `content.js` 的那一层。装有 Python 3 的 Mac 或 Linux 可以运行下面这行；Windows 使用 `py -m http.server 8000 --bind 127.0.0.1`。

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

在同一台电脑打开 [本地咖啡厅](http://127.0.0.1:8000/)。改好文件后刷新页面。结束预览时，回到终端按 **Ctrl + C**。相机和麦克风需要浏览器许可，手机上请用发布后的 HTTPS 店址体验。

电脑上已经装了 Node.js 的话，也可以在这个文件夹运行 `npm start`，打开终端显示的地址。模板里带了可以直接运行的网页，预览时无需下载依赖。

## 想改房间的颜色、家具或玩法

| 想动哪一部分 | 从哪里开始 |
| --- | --- |
| 墙纸、地板、灯光和主色 | [房间配色](src/palette.js) 和 [房间结构](src/room.js) |
| 蛋糕桌、道具和摆件 | [站点与道具](src/props.js)、[家具模型](src/models.js) 和 [模型文件夹](glb) |
| 镜头怎么转、站点放在哪儿、怎样从吹蜡烛过渡到全景 | [主场景](src/main.js) 和 [浏览操作](src/tour-controls.js) |
| 点开后的抽卡、刮券、胶卷、便签和信封 | [站点互动](src/stations.js) 和 [界面样式](styles) |

修改 3D 场景源码后，在仓库根目录依次运行 `npm ci`、`npm run build`，再刷新预览。前一个命令安装项目指定的开发工具，后一个把场景源码打包成浏览器读取的 `js/app.js`。发布时把重新生成的文件一起提交。

## 想让 AI 帮你改？

下载解压，把整个文件夹交给能编辑本地文件的代码助手，再把素材放进去。可以从这句开始：

> 这是一间已经能逛的 3D 生日咖啡厅。请先读 README.md、docs/customization.md 和 content.js。把寿星称呼改成「栗子」，替换我提供的窗前照片和信的正文；保留其他示意图与现有玩法。改完在本机打开，让我先看效果。

## 使用与分享

模板是静态网页。你可以把自己的版本放在 GitHub Pages 或其他支持静态网站的托管服务上。放进公开仓库的文件人人都能下载，包括原始尺寸的照片和录音。给朋友做私人礼物时，先确认哪些素材适合公开；只想让对方看到的内容，可以留在电脑上当面打开。

本项目的自编代码可按 [MIT 许可证](LICENSE) 使用和修改。随项目提供的模型、字体和配乐各有来源；发布你自己的版本时，请一并保留[第三方素材与署名](THIRD_PARTY_NOTICES.md)。
