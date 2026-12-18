# HGhub 实测可用插件集

本目录由仓库根目录的 `scripts/validate-external-plugins.py` 生成，用于 HGhub 的本地列表导入。插件来自下列公开仓库，HGhub 官方不分发或担保这些第三方内容源。

## 来源仓库

| 仓库 | 本次读取的发布清单 | 对应 commit |
| --- | --- | --- |
| [davncl-star/hghub-hongguo-plugins](https://github.com/davncl-star/hghub-hongguo-plugins) | `dist/manifest.json` | `c94bf1928f2dda1d5b7003f3e294cd74824c2883` |
| [skfunghk/hghub-plugins](https://github.com/skfunghk/hghub-plugins) | `manifest.json` | `6ddcba2ac9a0d159ecf8833a0424a17480d094ea` |
| [lionlee0724/hghub-plugin](https://github.com/lionlee0724/hghub-plugin) | `manifest.json` | `01efcb51635e57854ed2be4a21d07d1835330d66` |
| [leohenshuai/hghub-plugins](https://github.com/leohenshuai/hghub-plugins) | `manifest.json` | `bead33aaf7464107d5b3f06291f41d16d04ebfa1` |
| [poisonhs/HGhub-Plugin](https://github.com/poisonhs/HGhub-Plugin) | `manifest/manifest.json` | `3f2703098e9d97eff0d1c2a02a91e2325ca1b680` |

每个被收录插件实际选用的仓库、文件路径、版本、commit 和 SHA-256，均记录在 `report.json` 的 `results[].selected` 中。

## 做了什么处理

1. **只读取发布清单**：不混入仓库中的源码半成品、历史归档或测试插件。
2. **检查 HPP 文件**：通过 HGhub 的真实 Rust/QuickJS 宿主读取元信息，检查文件格式、插件 ID、版本和清单身份是否一致。
3. **按插件 ID 和代码哈希去重**：同 ID 优先尝试较高版本；失败时尝试其他仓库或版本；相同 ID 且代码哈希相同的文件不重复验证。
4. **按目标域名再次去重**：根据 `meta.linkDomains`、默认媒体 Referer、代码站点基址或实际 endpoint 识别目标域名。子域名归入所属注册域名；同域多个插件都通过时保留较高版本，其余在报告中标记 `duplicateOf`。
5. **验证真实内容链路**：从首页、信息流、分类或搜索取得真实条目，再获取详情、真实播放列表和分集 ID，调用 `media.prepare` 或 `live.prepare` 解析媒体。
6. **验证实际媒体数据**：通过 HGhub 的本地媒体会话代理取流，使用 FFprobe 检查音视频流，再用 FFmpeg 实际解码 2 秒。只返回一个视频地址不算验证通过。
7. **使用本机代理并提供直连回退**：本次主要经 `http://127.0.0.1:7897` 访问上游；自动模式下代理失败后进行一次直连复测。`local.kanju` 由直连回退验证通过。
8. **生成并回读导入包**：仅复制通过验证且去重后保留的插件，不修改其业务逻辑；最后通过 HGhub 分发器执行列表预览、安装和 `list` 回读，核对 ID、版本、路径及文件哈希。

## 本次结果

- 读取发布文件：170 个。
- 唯一插件 ID：125 个。
- 通过真实解析和实际解码：88 个，其中 HLS 78 个、普通视频 10 个。
- 按目标域名合并重复插件：8 个。
- 最终收录：**80 个插件，对应 80 个不同目标域名**。
- 未通过：37 个，具体阶段、错误码和代理/直连尝试见 `report.json`。

这里的 88 个是实际试播通过数，80 个是域名去重后的打包数；被域名合并的插件仍保留完整验证证据。

## 目录内容

```text
verified-plugins/
├── README.md       # 本说明
├── manifest.json   # HGhub 插件列表，使用相对路径
├── plugins/        # 最终保留的 80 个单文件插件
└── report.json     # 全部结果、来源、去重关系与媒体验证证据
```

## 导入 Android

1. 将整个 `verified-plugins` 目录复制到 Android 设备，保持 `manifest.json` 与 `plugins` 的相对位置不变。
2. 打开 **插件中心 → 导入与订阅 → 选择列表所在目录**，授权该目录。
3. 在目录中选择 `manifest.json`，确认要导入的插件。
4. 成人内容源默认隐藏；需要时在设置的“内容范围”中选择“完整”。

不要只复制单独的 `manifest.json` 或只授权列表文件，否则 Android 无法读取相对路径引用的兄弟插件文件。

## 重新生成

在 HGhub 仓库根目录执行：

```bash
python3 scripts/validate-external-plugins.py --update --proxy auto
```

需要 `git`、Rust/Cargo、FFprobe 和 FFmpeg。脚本会自动构建本仓库的 `dev_host`，也可以使用 `--proxy <地址>` 指定代理，或用 `--proxy off` 强制直连。

## 验证边界

本次验证证明所选样本在当时能够通过真实宿主解析、经媒体代理取得数据并由 FFmpeg 解码，不代表上游以后会持续可用，也不代表插件通过安全审核。它不是在 Android 真机 WebView 中完成的播放验收；HEVC、MPEG-4 等编码及具体 HLS 特性仍取决于设备的实际播放能力。
