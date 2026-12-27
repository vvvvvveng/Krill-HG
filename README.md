# Krill-HG

红果短剧（Hongguo）Krill 插件 —— 纯插件版，不依赖任何服务器。

## 地址怎么用

| 用途 | 地址 |
|---|---|
| **统一入口（添加到 Krill 用这个，永远不变）** | `https://raw.githubusercontent.com/vvvvvveng/Krill-HG/main/update.json` |
| 最新版 zip 直链（纯文本） | `latest.txt` |
| 每个版本各自的固定地址 | `versions/<版本>/update.json` 与 `versions/<版本>/hongguo-<版本>.zip` |

Krill 添加时只认统一入口 `update.json`：它写着当前最新版的版本号、zip 地址（`url`）和 SHA-256。
发新版时只需要把新 zip 放进 `versions/<新版本>/`，再改一次根目录的 `update.json`（版本号、url、sha256）。
Krill 启动时和每 6 小时会查一次这个地址，发现版本更高就自动下载新版并校验 SHA-256；旧版本的 zip 留在原地址不动。

## 当前版本

- 版本：2.0.1
- zip：`versions/2.0.1/hongguo-2.0.1.zip`（198818 字节）
- sha256：`665a040fea7b784ae36d96f5e11856852070648768b75715a6ec99540975f7b1`

## 在 Krill 里添加

```
https://raw.githubusercontent.com/vvvvvveng/Krill-HG/main/update.json
```

或直接打开：

```
krill://add-plugin?url=https%3A%2F%2Fraw.githubusercontent.com%2Fvvvvvveng%2FKrill-HG%2Fupdate.json
```
