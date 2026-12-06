# Pokemon World Mobile

宝可梦世界 移动网页版。

## 在线游玩

https://1059160611-cyber.github.io/pokemon-world-mobile/

iPhone 用 Safari 打开，点“分享 → 添加到主屏幕”，从桌面图标横屏启动。

## 部署方式

GitHub Actions 从最新 Release 的 `pokemon-world-ios-pwa.zip` 构建并发布 Pages，不把 70MB 的 index.html 写进 Git 历史。

## 更新游戏

1. 新建一个 Release，上传同名的 `pokemon-world-ios-pwa.zip`。
2. 打开 Actions → Deploy Pokemon World → Run workflow。
3. 等 1–3 分钟，线上地址不变。
