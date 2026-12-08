# proxy-rules

自用的分流规则补充，只放主流开源规则集（blackmatrix7、v2fly / MetaCubeX 等）没有覆盖的部分。

格式为通用的 classical 规则（`DOMAIN` / `DOMAIN-SUFFIX` / `IP-CIDR` …，不带策略字段），
Surge、Clash / Mihomo、Stash、Loon、Shadowrocket 都可以直接引用。

| 规则 | 内容 | 建议策略 |
| --- | --- | --- |
| [rule/Carrier.list](rule/Carrier.list) | 美国运营商 / MVNO 官网、SIM / eSIM 供应商、Wi-Fi Calling（ePDG / IMS）域名与 IP 段 | 住宅 IP 节点 |

## 使用

Surge / Loon / Shadowrocket：

```ini
RULE-SET,https://raw.githubusercontent.com/genguzzz/proxy-rules/main/rule/Carrier.list,运营商,no-resolve
```

Clash / Mihomo：

```yaml
rule-providers:
  carrier:
    type: http
    behavior: classical
    format: text
    url: https://raw.githubusercontent.com/genguzzz/proxy-rules/main/rule/Carrier.list
    path: ./rules/carrier.list
    interval: 86400
rules:
  - RULE-SET,carrier,运营商
```

主流规则集（blackmatrix7、v2fly 等）已覆盖的域名不放这里。

## 来源与许可

`Carrier.list` 合并自以下列表（去重、剔除无关条目）后在本仓库自行维护，各文件头部注明了来源：

- [itsCheney/StashConfig](https://github.com/itsCheney/StashConfig) `RuleSet/USCarrier.list`
- [HenryChiao/the_clash_ruleset](https://github.com/HenryChiao/the_clash_ruleset) `wificalling-us.list`（GPL-3.0）

本仓库以 [GPL-3.0](LICENSE) 发布。
