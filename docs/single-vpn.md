# 单一 VPN 方案研究

核查日期：2026-12-25。目标是在 iPhone 只开启一个 VPN，同时提供代理、IPv6、去广告和本机开发者服务连接；LiveContainer / SideStore 继续负责 IPA 签名和刷新。

## 当前结论

| 候选 | 本机反射/回环的当前证据 | IPv6、规则与 MITM | 判断 |
| --- | --- | --- | --- |
| 最新 Shadowrocket | 2.2.94 (3564) 有开关消失报告，项目维护者明确指出 TUN Included Routes 不能替代原开关 | 本项目可启用 IPv6 并保留规则和 MITM；规则不会重建反射服务 | 当前没有经本项目验证的最新版单 VPN 续签通路 |
| 最新 Surge | 官方 IP Rewrite 文档标明 iOS 6.2.0+ / Mac 6.13.0+ 已移除 `reflect`，原配置行会被接受但没有反射效果 | 支持双栈与 MITM，也不能据此恢复已移除的反射能力 | 不采用旧版 `10.7.0.1 = reflect` 教程作为最新版方案 |
| sing-box | 当前官方 TUN 文档仍明确提供 `loopback_address`，将 `10.7.0.1` 标为 SideStore/StosVPN 等效行为 | TUN 支持 IPv4/IPv6 地址；代理和域名规则可迁移，现有 Shadowrocket MITM/HTTPS 重写需要另做等价性验证 | 优先进行网络层原型验证，不承诺现有全部功能已迁移 |
| Loon | 官方文档和当前样例可确认 IPv6 等功能，本次未找到足以确认最新版反射能力的官方说明；查无示例不等于确定不支持 | App Store 3.5.5 更新说明包含 MitM 和 IPv6 改进 | 继续核实，不能把社区旧反射片段当成已验证方案 |

## sing-box 验证方向

官方 TUN 配置字段示意，**不是可直接替换现有配置的完整文件**：

```json
{
  "type": "tun",
  "tag": "tun-in",
  "address": ["172.18.0.1/30", "fdfe:dcba:9876::1/126"],
  "auto_route": true,
  "loopback_address": ["10.7.0.1"]
}
```

候选 iOS 客户端必须实际包含支持此字段的内核，并允许加载相应配置。不能只根据开源核心存在字段就宣称手机端已可用。优先验证：

1. 同时保留正常代理和 IPv4/IPv6 连通性，确认回环连接能够读取本机设备标识，SideStore 手动 Refresh 成功。
2. 迁移上游规则时保留策略与优先级，验证 Telegram、去广告和本机地址规则，继续使用每日同步生成资源。
3. 单独验证 MITM CA 与 HTTPS 重写的实现方式、更新后的保留行为；完成前不称为当前方案的完整替代。
4. 网络层与手动刷新成功后，再测试 LiveContainer 快捷指令、下一次定时触发和锁屏执行。

现有 SideStore 的固定端点设置应分别核对；旧版本会因接口存在 IPv6 地址而在自动探测时过滤掉候选 VPN。不能通过关闭整个代理客户端的 IPv6 来掩盖这个问题，应优先使用支持显式设备端点的版本。

## EMProxy + WireGuard 的边界

SideStore 当前仍提供 EMProxy 服务与 WireGuard 配置导出。EMProxy 官方说明要求接口级数据包反射；普通 WireGuard 代理节点支持并不能证明客户端满足该数据流。旧版也有 Shadowrocket / Surge / Stash WireGuard 配置失败报告。此路线在最新版 Shadowrocket 上仍未实测，不写入默认生成配置。

## 来源

- [Shadowrocket 2.2.94 同类问题与维护者说明](https://github.com/PallavAg/mobile-dive/issues/18#issuecomment-7991862782)
- [Surge 官方 IP Rewrite 文档](https://manual.nssurge.com/features/ip-rewrite.html)
- [sing-box 当前官方 TUN 文档](https://sing-box.sagernet.org/en/docs/configuration/inbound/tun/#loopback_address)
- [Loon 官方文档](https://github.com/Loon0x00/LoonManual)、[官方配置样例](https://github.com/Loon0x00/LoonExampleConfig)、[App Store 更新说明](https://apps.apple.com/us/app/loon/id1373567447)
- [SideStore 官方 EMProxy 实现说明](https://github.com/SideStore/em_proxy)
- [LiveContainer 内置 SideStore 的 EMProxy 设置](https://github.com/LiveContainer/SideStore/blob/LiveContainerSupport/SideStore/Views/Settings/Advanced/UserCustomizations/UserCustomizationsView.swift)
- [WireGuard 第三方客户端的历史兼容报告](https://github.com/SideStore/SideStore/issues/368#issuecomment-1579751439)
