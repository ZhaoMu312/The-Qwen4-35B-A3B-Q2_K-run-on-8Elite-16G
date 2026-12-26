# 手机 NPU 本地跑的「鹈鹕三件套」🦩

在 iQOO 13（16GB + 512GB）上用 **MobiInfer** 本地推理 Qwen4-35B-A3B（Q2_K 量化）生成的三个单文件 HTML 页面。

## 运行环境

| 项目 | 配置 |
|---|---|
| 手机 | iQOO 13，16GB + 512GB（骁龙 8 Elite） |
| 推理 | **MobiInfer**（Android，Qualcomm Hexagon NPU 后端） |
| 模型 | Qwen4-35B-A3B，Q2_K |
| 上下文 | 8K |
| temperature | 0.6 |
| 附加 | KV 快照秒恢复、弹性专家缓存扩缩容 |

## 文件

| 文件 | 标题 | 说明 |
|---|---|---|
| [赛博鹈鹕飞骑.html](赛博鹈鹕飞骑.html) | Cyber Pelican Rider | Canvas 游戏，支持键盘 + 触摸，带音效（AudioContext） |
| [鹈鹕测试v0.1.html](鹈鹕测试v0.1.html) | — | 早期测试版，内联 SVG 鹈鹕 |
| [影视大片.html](影视大片.html) | Cyberpunk Pelican | ⚠️ **目前尚不可用**，暂时打不开 / 运行不正常 |

全部是**单文件**，没有外部依赖，下载后浏览器双击打开即可。

## 许可

MIT
