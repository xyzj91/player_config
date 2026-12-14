# player_config

乐播 App 的线上配置。`config.json` 是 **AES-256-GCM 密文**（单行 base64），客户端启动时拉取解密。

## 文件

| 文件 | 用途 |
|---|---|
| `config.json` | 加密配置：节点 / headers / 协议常量 |
| `version.json` | 版本信息（暂未启用，示例数据） |

## config.json 解密方式

```
布局：nonce(12B) || tag(16B) || ciphertext        key_hex = cb79cd96…84e3f01 (32B)
明文：JSON，见下表
```

## 明文结构（关键字段）

| 字段 | 含义 | 备注 |
|---|---|---|
| `base_urls[]` | 候选节点（**bootstrap 拉不到时的备胎**） | 必须是**探活通过**的地址 |
| `tunnel.url` | 主用端点 `{origin}/nzdr.php/v7/logs` | 决定 App 能不能用 |
| `tunnel.health.url` | 探活端点 `{origin}/nzdr.php/v7/actuator_info` | **必须与 `tunnel.url` 同源** |
| `bootstrap.*` | 引导接口（COS `/info`，RSA-1024 解密得到实时节点表） | 极少变 |
| `headers` | 请求头（`pk-id` / `build-time` / `user-agent` 缺一不可） | 跟随官方版本 |
| `crypto.aes.key_hex` | `md5("{build-time}^~!@#[-{pk-id}")` | **与 headers 联动，改一个必须改另一个** |
| `playback.*` | 播放中转 `49.233.180.127:880` | 未变 |

## ★ 改动前必读

1. **不要提交明文**。改完必须重新加密，布局是 `nonce || tag || ct`（不是 `ct || tag`）。
2. **改完必须探活**，全部候选 `GET {origin}/nzdr.php/v7/actuator_info` → `HTTP 200` 且 body 去空格后 == `ok`：

   ```bash
   for h in ac.mudongmudong.com 23.224.44.132:22312 23.224.111.70:7788; do
     printf "%-26s " "$h"
     curl -s -m 5 -o /tmp/h.txt -w "http=%{http_code} " --noproxy '*' "http://$h/nzdr.php/v7/actuator_info"
     echo "body=[$(tr -d '\r\n' < /tmp/h.txt)]"
   done
   ```

3. **裸 IP 不要用**：`111.123.251.185:80` 的 `/nzdr.php/v7/*` 全部 **HTTP 418**（CDN 按 Host 白名单拦，`Server: SLT` / `Cache Hit` 都没有，响应头 `X-Cache-Lookup: Return Directly`）。同一台机器的域名 `ac.mudongmudong.com` 访问同路径却是 200 —— 所以必须是域名。
4. **`build-time` / `pk-id` / `key_hex` 三者是同一把钥匙**：`key_hex = md5("{build-time}^~!@#[-{pk-id}")`。只改一个 → 全站 `{"code":999,"msg":"request decrypt error 004"}`，换节点也救不回来。
5. **GitHub raw 有 CDN 缓存**，提交后 5–10 分钟才生效；App 还需**杀进程重开**才会重新拉配置（`DramaRepository` 的 `client` 是进程级单例）。

## 变更记录

| 日期 | 提交 | 改动 | 实测 |
|---|---|---|---|
| 2026-09-19 | `0f5be6fc` | 基线：`23.224.111.70:7788` 为主节点 | 当时可用 |
| 2026-12-14 19:53 | `42ddf63c` | 主节点改为 `111.123.251.185:80`（裸 IP） | **418，全站不可用** |
| 2026-12-14 20:27 | `59168f4` | 主节点改回域名 `ac.mudongmudong.com`；`health` 同源；`base_urls` 去掉 418 裸 IP | ac nav 200/0.25s、23.224.44.132 nav 200/0.39s；`23.224.111.70:7788` 拒连故未列入 |
