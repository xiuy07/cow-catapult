# 奶牛弹弹牧场 · Cow Catapult

独立的 3D 弹射小游戏，有七个关卡和三档难度。向左拖动奶牛并松手，也可以用滑杆调整发射角度和力度。金色虚线显示预计弹道，淡蓝点线保留上一次飞行。星级保存在当前浏览器。

[直接游玩](https://xiuy07.github.io/cow-catapult/) · [更新日志](CHANGELOG.md) · [视觉与操作设计](DESIGN.md)

## 本地运行

使用 Node.js 18 或更新版本，以及支持 WebGL 2 的浏览器。

```sh
npm ci
npm start
```

本地试玩地址为 http://127.0.0.1:4174/ 。测试命令为 npm test，发布前还会运行 npm run check 和 npm run privacy。
