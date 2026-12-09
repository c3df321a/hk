# hk · 海康威视摄像头云台控制与图像二值化

这是一个用 C++ 和 MFC 编写的 Windows 桌面程序。它通过海康威视 HCNetSDK 连接摄像头，在窗口内提供实时预览、云台方向控制和预置点操作，并用 OpenCV 把 RTSP 视频逐帧转换为黑白图像。

## 功能

- **实时预览**。输入设备 IP、SDK 端口和登录信息，登入后可预览第 1 路视频。
- **云台与预置点**。预览期间可控制云台上下左右转动和停止，也可设置、调用和删除 1–4 号预置点。
- **图像二值化**。OpenCV 单独读取 RTSP 流，将每帧转为灰度图，再用固定阈值 127 生成黑白图像，显示在右侧原始预览旁。

## 构建与运行

1. 在 Windows 上安装 Visual Studio 2022 的「使用 C++ 的桌面开发」工作负载，并安装 MSVC v143、对应的 x86/x64 MFC 组件和 Windows SDK。[Visual Studio 组件清单](https://learn.microsoft.com/en-us/visualstudio/install/workload-component-id-vs-build-tools?view=vs-2022)
2. 准备 [OpenCV 4.7.0 的 Windows x64 版本](https://github.com/opencv/opencv/releases/tag/4.7.0)。仓库已包含海康 SDK 的头文件、导入库及运行库。
3. 克隆仓库，打开 [`MFCApplication1.sln`](MFCApplication1.sln)，选择 **Debug / x64**。

   ```bash
   git clone https://github.com/c3df321a/hk.git
   ```

4. 在 `MFCApplication1` 项目属性中，将工程预设的绝对路径替换为当前机器上的路径。将下表中的头文件和库目录填到「VC++ 目录」，同时清理「C/C++ → 常规 → 附加包含目录」和「链接器 → 常规 → 附加库目录」中的旧路径，保留继承项。

   | 设置 | 值 |
   | --- | --- |
   | 包含目录 | `$(ProjectDir)head` 和 OpenCV 的 `build/include` |
   | 库目录 | `$(ProjectDir)lib` 和包含 `opencv_world470d.lib` 的 OpenCV x64 库目录 |
   | 链接器 → 输入 → 附加依赖项 | `HCNetSDK.lib`、`opencv_world470d.lib`，工程已配置 |

5. 生成解决方案。将 [`MFCApplication1/lib/`](MFCApplication1/lib) 顶层的 SDK DLL 和整个 `HCNetSDKCom/` 子目录复制到 `MFCApplication1.exe` 所在目录。把 OpenCV 的 `opencv_world470d.dll` 也放在同一目录。使用 OpenCV 的 FFmpeg 后端读取 RTSP 时，一并放入 OpenCV 包提供的 `opencv_videoio_ffmpeg470_64.dll`。

## 使用

1. 确保电脑能访问支持 HCNetSDK 的海康威视设备。运行程序，如果窗口启动时最小化，从任务栏打开即可。
2. 填写设备 IP、SDK 端口、用户名和密码，点击「登入」。界面预填的 SDK 端口为 `8000`，以设备实际设置为准。
3. 点击「播放视频」。要控制云台，可使用方向按钮和中间的「停止」按钮。当前界面上的「上」「下」文字与实际云台指令相反。要保存当前位置，从下拉框选一个预置点并点击「设置」，之后可用「调用」返回该位置。
4. 使用二值化前，在本地将 [`MFCApplication1Dlg.cpp`](MFCApplication1/MFCApplication1Dlg.cpp) 的 `VedioBinary()` 中写死的 RTSP 地址改为设备对应的流地址，再重新生成。这个地址独立于登录表单。开始预览后点击「二值化处理」，程序会在左侧小窗口显示处理结果。
5. 退出前，如果正在处理图像，先点击二值化区域旁的「停止」。然后点击「停止播放」和「注销」。如果停止预览后播放按钮变灰，重新登入即可开启下一次预览。

## 代码入口

| 文件或目录 | 作用 |
| --- | --- |
| [`MFCApplication1.cpp`](MFCApplication1/MFCApplication1.cpp) | 初始化 MFC 和海康 SDK，打开主对话框 |
| [`MFCApplication1Dlg.cpp`](MFCApplication1/MFCApplication1Dlg.cpp) | 设备登入、实时预览、云台控制、预置点与二值化处理 |
| [`MFCApplication1.rc`](MFCApplication1/MFCApplication1.rc) | 主窗口布局、按钮与对话框资源 |
| [`head/`](MFCApplication1/head) 和 [`lib/`](MFCApplication1/lib) | 海康 SDK 和播放相关组件 |
