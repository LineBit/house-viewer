# 自建房方案 · 3D 效果演示

公开链接：https://linebit.github.io/house-viewer/

手机/桌面交互版 3D 夜景微缩模型。

- 拖动旋转、双指/滚轮缩放、右键/双指平移
- 底部触控条（手机常显）：拆解 / 复位 / 旋转 / 退出，以及 1F / 2F / 3F / 屋顶 / 小间
- 桌面快捷键：E 拆解、R 复位、A 自动旋转、1–5 楼层、0/Esc 退出
- 双击楼层进入室内；手机自动启用竖屏焦距
- 模型使用 Draco + 512px 贴图压缩（约 2.56MB，commit `33c971f`）；页面与 vendor/模型/解码器从 jsDelivr 加载
- 维护：`index.html` 在 `work/build_site.py` 重新生成后提交推送；页面需 Pages 更新后生效（约 1 分钟）
