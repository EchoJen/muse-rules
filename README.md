# muse-rules

Muse 规则集，适用于 Stash。

## 使用方法

在 Stash 配置中添加 rule-provider：

```yaml
rule-providers:
  muse:
    type: http
    behavior: classical
    format: text
    url: https://raw.githubusercontent.com/EchoJen/muse-rules/refs/heads/main/muse.list
    path: ./ruleset/muse.list
    interval: 86400
```

然后在 rules 中引用（把「你的策略组」换成实际策略组名，并放在靠前位置）：

```yaml
rules:
  - RULE-SET,muse,你的策略组
```

## 规则内容

- DOMAIN-SUFFIX,metaaivm.com
- DOMAIN-SUFFIX,meta.ai
