# dsh-plugin-index

`n-pll` 自制的 DSH 插件索引源。

## 在 DSH 中添加这个插件源

打开 **插件 → 发现 → 添加索引源**，填入下面任一地址：

- JSON 地址：`https://raw.githubusercontent.com/n-pll/dsh-plugin-index/main/index.json`
- Git 仓库：`git+https://github.com/n-pll/dsh-plugin-index.git`

索引条目全部使用 Git 源安装（固定到每个仓库的提交 SHA），不依赖 npm 发布。

## 包含的插件

| 插件 | 当前版本 | 仓库 |
| --- | --- | --- |
| `dsh-zentao-hub` | `0.4.0-rc.1.1` | https://github.com/n-pll/dsh-zentao-hub |
| `dsh-jdpatterns` | `0.4.0-rc.1.3` | https://github.com/n-pll/dsh-jdpatterns |
| `dsh-restart-button` | `0.4.0-rc.1.1` | https://github.com/n-pll/dsh-restart-button |
| `dsh-skill-card-interview` | `0.4.0-rc.1.1` | https://github.com/n-pll/dsh-skill-card-interview |

## 更新条目

插件发新提交后，更新 `index.json` 中对应 `versions[].source.commit`、`version`、`publishTimestamp` 和 `engines.dsh`，然后提交并推送本仓库。

索引格式见 DSH 文档 `docs/user/guide/plugin-market.zh.md`。
