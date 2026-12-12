# Tag&Release 规范

## 版本号

遵守 `v<主版本号>.<次版本号>.<修订版本号>` 格式,例如 `v0.1.0`。字母 `v` 在实际发包的包名中应当去除。

> README 的版本徽章显示文字中,版本号不带 `v` 字母前缀。

### 版本号同步位置

版本号迭代时,同步更新以下位置:

| 位置 | 说明 | 是否带 `v` |
|:---:|:---:|:---:|
| 根 README 中英两版的版本徽章 | 文字与指向的 tag 链接 | 否 |
| `package.json` 的 `version` 字段 | 发包版本号 | 否 |
| `src/i18n/*.ini` 的 `[meta]` 段 | `for` 与 `endtime`(维护时间) | 是 |
| `version.index.md` | 当前版本号所在行 | 是 |

> 起始版本号默认为 `v0.1.0`;用户另有指定时以用户指定为准。

## Tag

遵守 `<版本号>` 格式。

## Release

遵守以下两种格式:

- 单版本: `<版本号>-dsh-<dsh 版本>`,例如 `v0.1.0-dsh-0.2.1-rc.1`。
- 范围: `<版本号>-dsh-<下界>_<上界>`,例如 `v0.3.0-dsh-0.2.1-rc.1_0.3.0-rc.1`。下界与上界均写完整版本号(含预发布后缀),用下划线连接;不得使用 `~` `^` `:` `?` `*` `[` 等字符,它们在 git 引用名中非法。

> 本插件的 Release 绑定于开发插件时使用的 dsh 版本或其连续范围(可能不是最新版);同一个 Release 内不做多版本适配。Release 名中的 dsh 段集合必须与 `package.json` 的 `engines.dsh` 一致;需要支持该范围之外的新版本时,必须迭代版本号并发布新的 Release。

## dsh 版本兼容

- 插件版本默认支持的 dsh 范围: `>=0.2.1-rc.1 <=0.2.1 || >=0.2.2-alpha.2 <=0.2.2 || >=0.3.0-rc.1 <=0.3.0`
- 该范围在组合包的 `package.json` 中以 `engines.dsh` 声明;必须按 `||` 分段书写,每段限定在同一个 `主.次.修订` 元组内,不得跨修订版本号。SemVer 只允许带预发布后缀的版本被"含同一元组且有预发布比较器"的段匹配,跨修订版本号的段会漏掉中间的预发布版本。
- 范围的依据与文档收录: 当前收录 `docs/dsh-dev-docs/dsh-0.2.2-rc.1/`、`dsh-0.2.2-rc.2/` 与 `dsh-0.3.0-rc.1/` 三份快照;dsh 0.2.1-rc.1 至 0.2.2-rc.1 之间 `docs/user/develop/` 有少量变动(`practice/dynamic-cordis` 与 `framework/events`),0.2.2-rc.1 至 0.2.2-rc.2 仅 `practice/llm-adapter` 更新,0.2.2-rc.2 至 0.3.0-rc.1 另更新 `practice/dynamic-cordis` 与 `practice/llm-adapter`。范围下界 `0.2.1-rc.1` 未随模板收录快照,查阅该版本原始文档需回官方仓库;上界取已核对的最新版本。
- 默认范围收窄或扩展时,同步更新官方文档收录目录、`engines.dsh` 与本段落。
- 收录、核对与保留流程见 [`dev-docs-collection-spec.md`](./dev-docs-collection-spec.md)。
- dsh 0.3.0 后续预发布或正式版本发布后,复核 `docs/user/develop/` 是否变化,必要时新增收录目录并同步本段落与 `engines.dsh` 范围。
