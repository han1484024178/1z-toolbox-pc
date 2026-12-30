# 1z工具箱 · PC 端云更新仓库

本仓库只存放 Windows PC 版「1z工具箱」的云更新清单与安装包，与手机端仓库 `han1484024178/1z-toolbox-android` 完全独立，发布互不影响。

| 端 | 仓库 | Release 标签 | 客户端读取的清单 |
| --- | --- | --- | --- |
| 手机端 | `han1484024178/1z-toolbox-android` | `1z-latest` | `app.json` |
| PC 端 | `han1484024178/1z-toolbox-pc`（本仓库） | `pc-latest` | `pc.json` |

## 客户端更新地址

- 清单：https://github.com/han1484024178/1z-toolbox-pc/releases/download/pc-latest/pc.json
- 程序包：`1z-toolbox-pc-v<版本>-app.zip`（解压到安装目录根，不含 `assets/`）
- 素材分卷：`assets-<sha256前12位>.zip`（按内容命名，内容未变的分卷客户端会跳过下载）
- 更新状态文件：安装目录下 `1z-update-state.json`（记录已安装版本与素材分卷）

## 发布方式

在 PC 工程根目录运行（需要本机 `release-pc\.github-token` 或环境变量 `GITHUB_TOKEN`）：

```powershell
powershell -ExecutionPolicy Bypass -File release-pc\publish-pc.ps1
```

脚本只读写本仓库的 `pc-latest` Release，不会触碰手机端仓库或 `1z-latest`。