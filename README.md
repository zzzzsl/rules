# rules

分流规则集总库。Loon / Surge / Shadowrocket 用 `.list`，Clash.Meta / mihomo 用 `.yaml`（behavior: classical）。

## 现有规则

| 规则 | Loon | Clash |
| --- | --- | --- |
| Meta Muse | `loon/muse.list` | `clash/muse.yaml` |
| 抖音 / 字节系 | `loon/douyin.list` | `clash/douyin.yaml` |
| 淘宝 / 天猫 / 阿里系 | `loon/taobao.list` | — |
| 京东 | `loon/jd.list` | — |
| 美团 / 大众点评 / 猫眼 | `loon/meituan.list` | — |

## Loon 订阅地址

配置里的 `[Remote Rule]` 段直接写（必须放在 `[Rule]` 之前，否则会被 GEOIP / FINAL 抢先命中）：

```
https://raw.githubusercontent.com/zzzzsl/rules/main/loon/muse.list, policy=Muse, tag=Muse, enabled=true
```

国内电商类规则指向 DIRECT（国内 App 走代理会触发风控，淘宝/京东/美团尤其明显）：

```
https://raw.githubusercontent.com/zzzzsl/rules/main/loon/taobao.list, policy=DIRECT, tag=Taobao, enabled=true
https://raw.githubusercontent.com/zzzzsl/rules/main/loon/jd.list, policy=DIRECT, tag=JD, enabled=true
https://raw.githubusercontent.com/zzzzsl/rules/main/loon/meituan.list, policy=DIRECT, tag=Meituan, enabled=true
https://raw.githubusercontent.com/zzzzsl/rules/main/loon/douyin.list, policy=DIRECT, tag=Douyin, enabled=true
```

也可以在 App 里添加：配置 → 远程规则 → 右上角 + → 粘贴上面的地址 → 策略选 DIRECT/节点组 → 保存并更新。

`.list` 文件里不带策略名，策略统一由远程规则这一行的 `policy=` 控制；想把淘宝改走某个节点组，只改那一处即可，不用动文件。

## 三份电商规则说明

- `loon/taobao.list`：淘宝/天猫主站 + alicdn/阿里云 OSS 等图片静态资源 + 阿里妈妈统计 + 支付宝跳转 + 菜鸟物流；末尾另有一整段「阿里系其他业务」（国际站、1688、闲鱼、飞猪、饿了么、钉钉、阿里云、高德、优酷、UC），不需要可整段删掉。
- `loon/jd.list`：京东全量 249 条，含 jd.com 系、360buy/京东云 CDN（jcloud 系列）、京东支付白条、京东物流仓配与各地云仓、京喜/七鲜/一号店/拍拍/海外站（jd.hk、jd.id、jd.ru、joybuy）。
- `loon/meituan.list`：meituan.com / meituan.net / sankuai.com / 大象 neixin.cn、大众点评 dianping.com 与图片域 dpfile.com、猫眼 maoyan.com、美团云 mtyun.com、美团单车 mobike.com。美团按城市出价，走代理会串城市、定位漂移，建议 DIRECT。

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
https://gh-proxy.org/https://raw.githubusercontent.com/zzzzsl/rules/main/loon/taobao.list
```

## 旧仓库

`zzzzsl/muse-rules`、`zzzzsl/douyin-rules` 已冻结，文件保留但不再更新，新改动只在本仓库。
