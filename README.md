# Gakumas-master

[gakuverse](https://github.com/storyxy3/gakuverse) 播放器使用的演出资料：歌曲、演出版本、偶像，以及从游戏官方服务器下载素材所需的索引。播放器启动时会来这里检查有没有新版本。

## 文件

- `latest.json`：当前版本的信息，包括版本号、资料文件名、大小和 SHA-256
- `live-catalog-<sha>.json`：资料本体，文件名取自内容的 SHA-256

## 更新

每小时按游戏的主数据检查一次，只有资料内容变化时才会提交新版本。

## 地址

- `https://cdn.jsdelivr.net/gh/storyxy3/Gakumas-master@main/latest.json`（国内优先）
- `https://raw.githubusercontent.com/storyxy3/Gakumas-master/main/latest.json`

## 声明

这是非官方的爱好者资料，整理自《学园偶像大师》的游戏数据，版权属于原权利人，与万代南梦宫娱乐和 QualiArts 没有任何关系。
