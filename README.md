# AI 相机模拟效果 · ai-camera-simulator

将用户照片制作成理光负片、富士胶片、柯达色彩或奥林巴斯 CCD 风格，输出上下分屏相机展示图和独立效果照片。

## 安装

在支持 GitHub 链接导入的平台中，粘贴本仓库地址 `https://github.com/1NWZ/ai-camera-simulator`。如果平台要求提供技能文件的链接，请使用根目录的 [SKILL.md](SKILL.md)。

仓库根目录包含完整技能，`scripts/`、`references/` 和 `assets/` 与 `SKILL.md` 同级。如需手动安装，也可以下载 [ai-camera-simulator.zip](ai-camera-simulator.zip)，解压后使用内层的 `ai-camera-simulator/` 文件夹。

## 当前规则

- 有氛围描述时直接选择合适效果，不要求用户先选品牌菜单。
- 对话简短自然、亲切；换色调直接处理，不重复确认。
- 包含最新 CCD、理光与柯达色彩规则、参考图库和相机素材。
- 默认 3:4 上下等分拼图，上屏展示原图，下屏展示效果照。

## 模型调用

本次完整包指定 Seedream 5.0 Pro 用于生图和图像编辑（endpoint：`ep-20260914155654-cjmcd`），Doubao 2.0 Lite 用于文本理解、效果分析与提示词整理（endpoint：`ep-20260914174304-5d8v2`）。API 凭据从运行环境读取，不包含在 Skill 中。若运行环境无法调用这些部署，应明确说明限制，不静默替换模型。

## 使用示例

上传照片并说：“帮我用这个 Skill 修一下图片色调，我想要日系胶片一些的滤镜。”

也可直接指定：“理光负片”“富士胶片”“柯达色彩”或“奥林巴斯 CCD”。

图像制作需要可用的 AI 图像编辑工具；代码后期依赖 Python 3、Pillow 和 NumPy，详见 [SKILL.md](SKILL.md) 与 [scripts/requirements.txt](scripts/requirements.txt)。

参考照片按用户提供的风格素材保留，品牌名称用于创作方向，不代表官方色彩标定。未额外授予第三方图片的再分发许可。

## 开源许可

仓库和压缩包内的原创 Skill 文本与代码采用 [MIT License](LICENSE)。参考照片与相机素材不在 MIT 授权范围内，详见 [第三方素材说明](THIRD_PARTY_NOTICES.md)。

