# 小满 🌾

> 小满胜万全。

小满是一款面向广东工业大学与长沙理工大学学生的校园聚合应用（Android），
把课表、成绩、考试、空教室、通知、校历、待办便签收进一个面板里。
不用在几个系统之间来回跳，打开就是今天要看的东西。

## 下载安装

到 [Releases](https://github.com/xixie552/xiaoman/releases) 下载最新版
`xiaoman.apk` 安装即可。装好之后不用再找安装包：应用启动时会自动
检查新版本，有更新会弹窗提示，点一下在应用内下载并安装；
也可以在「我的 → 关于我们 → 检查更新」手动检查。

## 功能

- **双校支持**：广东工业大学 / 长沙理工大学，登录分学校、数据隔离；
  两校课表节次时间分别按各自作息显示。
- **课表**：登录学校教务系统后整学期一次导入；左右滑换周、长按空格加课、
  手动添加课程、课程详情与备注；当前教学周自动识别，识别不准可在
  课表页手动调周，日期随之同步。
- **成绩与考级**：绩点计算（按学期分组、学分加权）；广工考级成绩同步
  （长理不显示考级与课程作业入口）。
- **考试安排**：同步考试时间、考场与座位，主页考试倒计时。
- **空闲教室**：按校区、楼栋（横滑分类）、日期查看空闲 / 有课 / 考试 / 借用。
- **通知公告与学期校历**：学校官网公开栏目，选校后未登录可看通知；
  学期校历与放假倒计时登录后显示。
- **宿舍电量**：长沙理工大学宿舍剩余电量查询（仅查询，不充值）。
- **主页组件**：天气与下一节课、金句、待办作业、备忘便签、番茄钟、
  考试/放假倒计时等，可编辑排序与增删，布局保存在本机。
- **课程提醒**：前晚预告、早课提醒、晚课提醒，时间可自定义。
- **外观**：深浅色、主题色彩、字体、底栏样式，液态玻璃 / 磨砂玻璃
  （高斯模糊）两种材质，设置均保存在本机并记住。
- **应用内更新**：通过 GitHub Releases 检查新版本，应用内下载并安装
  （见下文「发版与应用内更新」）。

## 数据与隐私

- 学号和密码仅在学校官方登录页输入，应用不读取、不保存、不上传密码；
  登录态复用系统 WebView 的 Cookie。
- 导入的课表、同步的成绩/考试/考级、待办、便签、头像、昵称及全部
  自定义设置仅保存在本机，不上传服务器。
- 天气按所选学校固定坐标查询公开气象服务，无需定位权限。

## 非官方声明

小满为个人开发的非官方应用，与广东工业大学、长沙理工大学及其教务系统
无任何隶属、合作或授权关系，不冒充任何官方应用。应用内数据来自用户
本人登录学校系统后的同步结果及学校官网公开栏目，一切信息以学校官方
发布为准；因数据延迟或解析差异造成的后果，开发者不承担责任。

## 项目结构

```
xiaoman-project/
├── README.md
├── LICENSE.md            # 许可证待定说明
├── .gitignore
├── version.json          # 发版时随 Release 上传的版本信息模板
├── docs/
│   └── release.md        # 发版与应用内更新说明
└── android-build/
    ├── build.sh          # 无 Gradle 手工构建脚本
    └── app/
        ├── AndroidManifest.xml
        ├── assets/       # 界面与逻辑（index.html、import_parser.js）
        ├── res/          # 图标与主题
        └── src/com/niguang/campus/
            ├── MainActivity.java          # 原生层：登录导入、同步、提醒、更新
            ├── UpdateFileProvider.java    # 更新包安装用的 FileProvider
            ├── CourseReminderReceiver.java
            └── PomoReceiver.java
```

界面为单文件 Web 应用（`assets/index.html`）运行于 WebView，
原生层（Java）负责教务登录导入、数据同步、系统通知与应用内更新，
两者通过 `AndroidImport` JavaScript 桥接通信。

## 构建说明

构建不使用 Gradle，使用 `aapt2 + javac + d8 + zipalign + apksigner`
手工打包。以下工具不随仓库分发，需本机自备：

- JDK 17（设 `JAVA_HOME`，或放到 `android-build/tools/` 下）
- Android SDK build-tools 34 与 platform 34
  （放到 `android-build/sdk/` 下，或用 `ANDROID_BUILD_TOOLS` /
  `ANDROID_JAR` 环境变量指定）
- 签名 keystore（用 `KEYSTORE` / `KEYSTORE_PASS` / `KEY_PASS`
  环境变量指定；**keystore 切勿提交到仓库**）

```bash
cd android-build
bash build.sh          # 产物默认输出到 android-build/小满.apk
```

包名 `com.niguang.campus`，minSdk 26，targetSdk 34。
覆盖安装要求签名一致且 `versionCode` 递增。

## 发版与应用内更新

更新源为 GitHub 仓库 `xixie552/xiaoman` 的 Releases。
应用启动时静默检查、「我的 → 关于我们 → 检查更新」可手动检查；
有新版时弹窗显示更新说明，应用内下载 APK 后调系统安装程序
（首次需按系统引导允许「安装未知应用」）。

发版步骤与 `version.json` 格式见 [docs/release.md](docs/release.md)。

## 许可证

许可证待项目所有者决定，见 [LICENSE.md](LICENSE.md)。
