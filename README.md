# 渡劫博客 · HarmonyOS NEXT 客户端

基于 ArkTS + ArkWeb 的 WebView 套壳客户端，加载 `https://blog.dujie.cc/`。跟随网站更新，无需重新打包即可看到博客最新内容。

## 工程信息

- 应用名：渡劫博客
- 包名（bundleName）：`com.dujie.blog`
- 版本：1.0.0
- 目标平台：HarmonyOS NEXT（phone / tablet）

## 本地编译（需 DevEco Studio）

HarmonyOS HAP 的编译依赖华为 DevEco Studio 与 HarmonyOS SDK，**Linux 环境无法编译**，需在 Windows / macOS 上操作：

1. 安装 DevEco Studio（建议 5.0+，HarmonyOS NEXT SDK API 12+）。
2. 打开本仓库根目录，等待依赖同步（ohpm install）。
3. 连接真机或启动模拟器，点击 Run 运行；或菜单 Build → Build HAP(s)/APP(s) 构建安装包。
4. 产物路径：`entry/build/default/outputs/default/entry-default-signed.hap`（签名后）。

## 说明

- `entry/src/main/ets/pages/Index.ets` 中的 `url` 即博客地址，改它即可换源。
- 已申请 INTERNET 权限；相册/相机权限用于网页内上传图片。
- 返回键逻辑：WebView 可后退则后退，否则双击退出。

## 许可

基于开源 WebView 套壳模板改造，MIT。
