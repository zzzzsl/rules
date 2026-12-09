# rules

分流规则集总库。Loon / Surge / Shadowrocket 用 `.list`，Clash.Meta / mihomo 用 `.yaml`（behavior: classical）。

## 现有规则

- **Meta Muse**：`loon/muse.list` / `clash/muse.yaml`
- **抖音 / 字节系**：`loon/douyin.list` / `clash/douyin.yaml`

## Loon 订阅地址

配置里的 `[Remote Rule]` 段直接写：

```
https://raw.githubusercontent.com/zzzzsl/rules/main/loon/muse.list, policy=Muse, tag=Muse, enabled=true
```

抖音类规则一般指向 DIRECT：

```
https://raw.githubusercontent.com/zzzzsl/rules/main/loon/douyin.list, policy=DIRECT, tag=Douyin, enabled=true
```

## Clash 订阅地址

```yaml
rule-providers:
  muse:
    type: http
    behavior: classical
    format: yaml
    url: https://raw.githubusercontent.com/zzzzsl/rules/main/clash/muse.yaml
    path: ./ruleset/muse.yaml
    interval: 86400

rules:
  - RULE-SET,muse,Muse
```

## 国内拉不到 raw

在地址前加镜像前缀，例如：

```
https://gh-proxy.org/https://raw.githubusercontent.com/zzzzsl/rules/main/clash/muse.yaml
```

## 旧仓库

`zzzzsl/muse-rules`、`zzzzsl/douyin-rules` 已冻结，文件保留但不再更新，新改动只在本仓库。
