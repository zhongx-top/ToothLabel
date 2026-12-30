# ToothLabel

Windows 牙齿图像标注工具。支持逐颗勾画牙齿、框选牙列、AI 悬停分割和 FDI 牙号检查。标注保存为 Labelme 格式的 JSON。

**[下载 Windows x64 免安装版](https://github.com/zhongx-top/ToothLabel/releases/latest/download/ToothLabel-Windows-x64.zip)** · [查看版本说明和对应源码](https://github.com/zhongx-top/ToothLabel/releases) · [反馈问题](https://github.com/zhongx-top/ToothLabel/issues)

## 从打开图片到完成一颗牙

1. 将 ZIP 完整解压到可写目录，双击 `ToothLabel.exe`。请保留同目录的 `_internal` 和 `models`。无需单独安装 Python。
2. 按 **Ctrl+U** 打开图片目录。需要聚焦牙列时按 **W** 画出 `teeth` 框，按 **F** 在牙列和原图之间切换。
3. 按 **E**，将鼠标移到目标牙齿内部。预览轮廓合适时单击，核对建议牙号，按 **Enter** 确认。也可以直接输入正确牙号。
4. 按 **R** 拖动控制点修正边界，按 **D** 进入下一张。默认在图片旁自动保存同名 JSON，下次启动会尝试恢复上次的目录和图片。

首次处理已有标注时，建议先备份数据。AI 在本地推理，优先使用支持 DirectML 的 GPU，不可用时回退到 CPU。请逐颗核对结果，尤其是牙齿重叠、缺牙和图像边缘区域。

## 快捷键

| 按键 | 操作 |
| --- | --- |
| Q / W / E | 多边形 / 牙列矩形 / AI-Points，再按一次退出 |
| R | 切换编辑形状 |
| F | 聚焦牙列 / 原图 100% 居中 |
| T | 显示或隐藏 teeth 框 |
| A 或 ← / D 或 → | 上一张 / 下一张 |
| ↑ / ↓ | 切换已标注对象 |
| Ctrl+E / Delete / Ctrl+Z | 修改标签 / 删除 / 撤销 |
| Ctrl+滚轮 / Ctrl+F | 缩放 / 适应窗口 |
| Esc | 取消当前绘制 |

## 牙号与缺牙检查

程序根据已有轮廓和 FDI 顺序建议牙号。文件名含 `upper` 或 `lower` 时可检查上下颌。重复牙号、错颌、顺序颠倒、非法标签和已知缺牙冲突会提示确认。允许缺牙和未完成的标注。

可选的 `fdi.txt` 放在打开的目录、上一级或直接子目录。只使用唯一且格式有效的文件。每个象限填 7 或 8 个位置，缺牙填 0。例如下颌缺少 46 时，从 47 向前牙方向标注会跳过 46，建议 45。

```text
[17,16,15,14,13,12,11],[21,22,23,24,25,26,27]
[47,0,45,44,43,42,41],[31,32,33,34,35,36,37]
```

## 更新

默认启动时检查 GitHub 最新正式版。在 **帮助 → 检查更新** 中也可以手动检查，或取消勾选 **启动时检查更新**。确认后自动下载、校验 SHA-256、替换程序和模型并重启。更新前请保存标注，关闭其他 ToothLabel 窗口。

网络受限时可从 Releases 手动下载到新目录，复制旧目录的 `ToothLabel.ini` 和 `ToothLabel.yaml` 以保留设置。请将图片和标注放在程序目录之外。

## 许可与致谢

ToothLabel 基于 [Labelme 7.0.4](https://github.com/wkentaro/labelme/tree/v7.0.4) 修改，桌面程序按 [GPL-3.0-only](https://opensource.org/license/gpl-3-0) 发布。对应桌面源码和构建说明位于每个 Release 的 `ToothLabel-Source.zip`。推理使用 RF-DETR 分割模型和 ONNX Runtime。仅用于图像标注。提交问题时请勿上传可识别个人身份的病例资料。
