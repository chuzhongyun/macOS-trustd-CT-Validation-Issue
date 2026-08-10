# macOS TLS 证书验证失败：trustd / Certificate Transparency 缓存异常

**结论先行**：macOS 系统信任服务 `trustd` 的 Certificate Transparency（证书透明度，CT）数据缓存异常，导致系统将所有 HTTPS 证书错误判定为"不符合标准"。删除 `trustd` 的 `SupplementalsAssets` 缓存并使其重新生成 CT 数据后恢复正常。

---

## 1. 故障现象

### 1.1 环境

- 系统：macOS 15.7.9
- 安装方式：Hackintosh（黑苹果，OpenCore 引导）

### 1.2 症状

| 客户端 | 结果 |
|---|---|
| Safari / macOS 原生 HTTPS 访问 | 多个网站失败，报 `x509: certificate is not standards compliant` |
| Microsoft Edge | 正常 |
| curl | 正常 |

### 1.3 已排除的因素

- 网络连通性正常，DNS 解析正常
- 代理非诱因
- 服务器证书链本身无普遍性问题

问题集中于 **macOS 系统级证书信任验证（`trustd`）**。

---

## 2. 排查过程

### 2.1 排除系统时间问题

```bash
date
systemsetup -getusingnetworktime
```

系统时间与网络时间同步正常，排除时间错误导致的证书有效期误判。

### 2.2 排除网络与代理问题

```bash
curl -Iv https://目标网站 --noproxy "*"
```

输出 `SSL certificate verify ok`，且 Edge、curl 均正常，排除以下可能：

- HTTPS 代理劫持
- DNS 导致的证书替换
- 网络中间人攻击

### 2.3 定位至 macOS Trust Framework

```bash
security verify-cert
```

关键输出：

```text
Certificate Transparency validation required for this use
certificate is not standards compliant
```

问题并非普通证书链错误，而是 **Certificate Transparency（CT）验证失败**。

### 2.4 定位至 trustd

```bash
log show --predicate 'process == "trustd"'
```

关键日志：

```text
OTATrust: unable to create TrustedCTLogs from asset file
TrustedCTLogs.plist
No such file or directory
```

表明 `trustd` 未能加载 CT 信任日志。

---

## 3. 根因分析

### 3.1 系统证书资产完好

检查系统证书资产目录：

```bash
ls /System/Library/AssetsV2/com_apple_MobileAsset_PKITrustStore
```

资产完整，包含：

```text
TrustedCTLogs.plist
TrustedCTLogs_nonTLS.plist
SystemRootCertificates.keychain
```

排除根证书丢失、PKITrustStore 下载失败、系统证书包损坏等可能。

### 3.2 异常点：trustd 运行目录缓存缺失

检查 `trustd` 运行目录：

```bash
ls /private/var/protected/trustd/
```

系统资产中的 `TrustedCTLogs.plist` 存在，但 `trustd` 运行目录未正确生成对应缓存文件。

正常流程：

```text
MobileAsset PKITrustStore
        ↓
trustd 读取
        ↓
生成 CT 缓存
        ↓
证书验证通过
```

实际流程：

```text
MobileAsset PKITrustStore
        ↓
trustd 读取
        ↓
CT 缓存缺失
        ↓
TLS 验证失败
```

**根因**：macOS 更新后，`trustd` 的 CT 补充资产缓存异常，未与 PKITrustStore 数据正确同步，导致系统级 TLS 验证失败。

---

## 4. 解决方案：重建 trustd 的 SupplementalsAssets

停止 `trustd`（launchd 会自动拉起，无需手动启动）：

```bash
sudo killall trustd
```

删除其补充资产缓存：

```bash
sudo rm -rf /private/var/protected/trustd/SupplementalsAssets
```

强制重启 `trustd`，使其重新读取资产并重建缓存：

```bash
sudo launchctl kickstart -k system/com.apple.trustd
```

若上一步不可用，可改为再次执行 `sudo killall trustd`（launchd 会重新拉起进程）。

重建后生成：

```text
TrustedCTLogs.plist
TrustedCTLogs_nonTLS.plist
OTAPKIContext.plist
```

---

## 5. 验证结果

重新执行证书验证：

```bash
security verify-cert
```

恢复输出：

```text
TrustCertificateTransparency = 1
```

- CT 模块恢复
- `trustd` 运行正常
- 系统证书验证恢复正常

---

## 6. 与黑苹果 / SIP 的关系

系统为黑苹果环境，SIP 处于自定义状态：

```text
csr-active-config %03%08%00%00
```

最终修复过程：

- 未修改 EFI 配置
- 未恢复 SIP
- 仅重建 `trustd` 缓存即恢复正常

结论：黑苹果环境仅增加了排查复杂度，实际故障为 macOS `trustd` / CT 资产缓存异常，与 SIP 或 OpenCore 本身无关。

---

## 作者

- [chuzhongyun](https://github.com/chuzhongyun)
- [ChatGPT](https://chatgpt.com/)