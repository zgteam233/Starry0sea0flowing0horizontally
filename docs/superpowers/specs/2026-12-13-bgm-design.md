# 背景音乐（BGM）短设计

日期：2026-12-13
状态：已确认（用户批准短设计，要求按 `.\script\build -t release -c msvc` 构建）

## 意图

把 `assets/bg.mp3` 作为整局游戏的背景音乐：从标题画面开始播放，进入剧情、地图、菜单时持续循环，退出游戏时停止。

## 目标

- Qt 桌面版启动后自动循环播放 `assets/bg.mp3`。
- 音乐文件缺失、Qt Multimedia 不可用或音频设备失败时，游戏照常运行，只是没有音乐。
- Release 构建与安装包自动带上 `bg.mp3`。

## 非目标

- 终端版不出声（跨平台终端音频依赖外部程序，收益不大）。
- 不做音量滑杆、静音开关、多曲目切换或淡入淡出。
- 不修改剧情脚本、存档格式或地图逻辑。

## 约束

- 项目是 C++23 + Qt 6 Widgets；Qt 与终端版共存。
- Qt Multimedia 属于可选模块：未安装时也必须能编译、能玩。
- 运行时资源路径以可执行文件所在目录为基准（`applicationDirPath()/assets/bg.mp3`），与字体加载方式一致。
- 打包走现有 `install(DIRECTORY assets/ ...)`。

## 备选方案

1. **QMediaPlayer + QAudioOutput（选用）**：Qt 自带 FFmpeg 后端，跨平台、支持 MP3 与无限循环；Multimedia 缺失时可用编译宏整体关闭。
2. **平台原生播放器**：Windows 用 MCI、Linux 调 `aplay/ffplay`、macOS 调 `afplay`。无 Qt 依赖，但要为每个平台写代码、还要管理子进程与退出清理，明显更重。
3. **终端版 + Qt 版都做原生音频**：覆盖更全，但终端版并非主要体验，违背非目标，排除。
4. **不做**：不满足需求，排除。

## 设计

### CMake

- `find_package(Qt6 QUIET COMPONENTS Widgets OPTIONAL_COMPONENTS Multimedia ...)`。
- 若 `TARGET Qt6::Multimedia`：链接 `Qt6::Multimedia`，并定义 `HZ_QT_MULTIMEDIA`；否则打印状态并保持无音乐。
- Qt 桌面版构建后，把 `assets/bg.mp3` `copy_if_different` 到 `$<TARGET_FILE_DIR:huazhitumi>/assets/`（源文件不存在时跳过该命令）。
- 现有 `windeployqt` 会自动带上 Multimedia 的 DLL 与 FFmpeg 插件。

### Qt 前端（`src/qt_frontend.cpp`）

- 在 `HZ_QT_MULTIMEDIA` 下新增 `startBackgroundMusic(QCoreApplication&)`：
  - 拼出 `applicationDirPath()/assets/bg.mp3`；文件不存在则 `qWarning` 并返回。
  - 创建 `QAudioOutput`（父对象为 `QApplication`），音量 `0.5`。
  - 创建 `QMediaPlayer`（父对象为 `QApplication`），设置音频输出、`QMediaPlayer::Infinite` 循环、`QUrl::fromLocalFile(path)`，然后 `play()`。
  - 连接 `errorOccurred` 到 `qWarning`，播放失败不影响游戏。
- 在 `runQtFrontend()` 中 `QApplication` 构造完成后、`app.exec()` 之前调用。
- 播放器随 `QApplication` 析构而停止，退出路径无需额外处理。

## 交给实现者的决定

- 注释措辞、日志文本、是否需要显式 `stop()` 均可按代码风格自行决定。
- 构建验证使用 `.\script\build -t release -c msvc`；音频实际听感需人工在桌面环境确认。
