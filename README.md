# 人体透视镜 3D

对着摄像头，或上传一张照片、一段视频，看见皮肤下面的三维骨骼和肌肉；点一下疼的地方，查它是哪一块骨、哪一条肌肉，以及这个位置常见的疼痛原因。

**在线使用：<https://goupaishalujiqi.github.io/xray-mirror-3d/>**

制作：[@goupaishalujiqi](https://github.com/goupaishalujiqi)

## 功能

- **三种画面来源**：摄像头实时追踪、上传照片、上传视频，另有不需要摄像头的示例人体。
- **真实比例的三维解剖模型**：206 块骨骼、28 颗牙、425 条肌肉、椎间盘、肋软骨、半月板、大脑和眼球。
- **跟着身体动**：全身 33 个关节点、面部 478 个点、每只手 21 个点；张嘴时下颌打开，手指逐节弯曲。
- **点击定位**：点中的具体结构（如“第 3 腰椎”“右长收肌”）加上约 35 个疼痛分区的解剖说明、常见原因和需要就医的信号。
- **两种质感**：实体、X 光；可只看骨骼、只看肌肉或叠加，可显示大脑。
- **手机轻量模式**：手机上自动开启，模型面数约为完整版的四分之一。网址后加 `?lite` 或 `?full` 可强制开关。

所有画面只在浏览器本地处理，不会上传。

## 本地运行

```bash
python3 -m http.server 8000
# 打开 http://localhost:8000
```

摄像头只在 HTTPS 或 localhost 下可用。

## 文件

- `index.html`：整个应用，三维模型数据内嵌其中。
- `vendor/`：MediaPipe 追踪模型与运行库、three.js。随站点一起部署，页面不依赖外部 CDN。

## 声明

这是解剖学科普工具。画面里的骨骼和肌肉是按身体关键点摆放的标准人体模型，不是使用者本人的医学影像，不能用于诊断。疼痛持续、加重或伴随危险信号时请就医。页面里的医学说明未经医生审核。

## 致谢与许可

- 创意来自 Hashem Al-Ghaili 的 “X-ray mirror”。
- 三维解剖模型：[Z-Anatomy](https://www.z-anatomy.com/)（CC BY-SA 4.0），源自 BodyParts3D，© DBCLS（CC BY-SA 2.1 日本）。本项目中的模型经过减面和重新绑定，同样按 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.zh-hans) 共享；再分发时请保留页面底部的署名。
- 人体、手部、面部追踪：[MediaPipe](https://github.com/google-ai-edge/mediapipe)（Apache-2.0）。
- 渲染：[three.js](https://threejs.org/)（MIT）。
