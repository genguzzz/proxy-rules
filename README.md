# proxy-rules

自用的分流规则补充，只放主流开源规则集（blackmatrix7、v2fly / MetaCubeX 等）没有覆盖的部分。

格式为通用的 classical 规则（`DOMAIN` / `DOMAIN-SUFFIX` / `IP-CIDR` …，不带策略字段），
Surge、Clash / Mihomo、Stash、Loon、Shadowrocket 都可以直接引用。

| 规则 | 内容 | 建议策略 |
| --- | --- | --- |
| [rule/Carrier.list](rule/Carrier.list) | 美国 SIM / eSIM 运营商官网与 Wi-Fi Calling（ePDG）域名 | 住宅 IP 节点 |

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

上游规则集已经覆盖的域名会从这里移除，避免重复维护。
