# WorkTime iOS 版（独立仓库）

> iOS 从 Android 仓库 **worktime-app** 拆出，版本号、CI、功能入口全部独立。
>
> - iOS 版本：**1.0.0**（不跟 Android 的 1.1.x）
> - Bundle ID：`com.worktime.tracker`
> - 模板：Capacitor 6（Swift 桥接插件 `ios/App/App/WorkTimePlugin.swift`）
> - 网页层：`index.html`（单文件，从 Android 版拷贝后按 iOS 分叉）

## 目录

```
index.html                  iOS 版网页（APP_VERSION=1.0.0；隐藏「检查更新」；iOS 分支 wtIsIOS()）
manifest.json sw.js         独立 PWA 配置，SW 缓存名 worktime-ios-v1
ios/                        Xcode 工程 + WorkTimePlugin.swift
ios/App/App/Info.plist      定位权限文案 + UIBackgroundModes(location)
.github/workflows/build-ios.yml   仅本仓库自己的 macOS CI（macos-15 模拟器验证）
```

## 与 Android 版的差异

```
版本号独立       iOS=1.0.0 起（Android 1.1.x 不影响）；README 不再有 Android 版本表
应用内更新       不提供（App Store 规则），设置页「检查更新」隐藏，JS 里 checkUpdate 直接返回
原生插件         WorkTimePlugin.swift 22 个方法：定位/围栏/JSON 存储/本地通知/权限诊断
                 BaiduMap 不移植（iOS 走网页地图）；Updater 不移植
后台能力         显著位置变化 + 圆形围栏监控；无安卓前台常驻服务
```

## 构建

```
GitHub Actions → Build iOS (simulator check) → workflow_dispatch（runner: macos-15-intel，arm64 配额抢不到时用 intel 更稳）
或本地 macOS：npm install && npx cap sync ios，Xcode 打开 ios/App/App.xcworkspace
```

真机 IPA/TestFlight 需要 Apple Developer 账号与签名 Secrets，步骤见工作区 `WorkTime-iOS上架步骤单.md`。

## 版本约定

```
改 iOS 版：只改本仓库 index.html 里的 APP_VERSION（1.0.0 → 1.0.1 …）与 sw.js 的 worktime-ios-vN
Android 版在另一个仓库 worktime-app 维护，互不触发构建
```
