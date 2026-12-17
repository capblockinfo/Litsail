# Litsail × XBoard · 0.2.0

[Download the plugin](https://gfan.io/LitsailPartner.zip) · [GitHub mirror](./LitsailPartner.zip) · [简体中文](#中文接入说明) · [Other languages](https://gfan.io/xboard.html)

**No provider registration required.** In your provider’s account page, choose “Import into Litsail and authorize ad-free access”. Litsail saves the full subscription without connecting. Use a verified node from that active plan to hide ads. No domain registration is required. The panel, API and subscription must use the same HTTPS host and port without redirects. Requires iOS app 1.1.10 or Android app 1.0.21 or later. Never share private links or tokens. Check availability in your store before enabling the button. Older releases cannot redeem partner tickets.

```text
SHA-256  8e24e3f13666bcf7457dedecbfb51ef38a365a11ba682afab6a6b6bbe51b4196
```

### What users authorize

Users sign in on your own website, then explicitly allow Litsail to verify subscription ownership, validity and expiration. An active account suppresses ads while connected through verified nodes from that account. Switching providers, mixing sources or disconnecting restores normal advertising rules. The entitlement never upgrades the account to Pro. Existing purchases stay in effect.

A positive check lasts at most five minutes and ends earlier at the subscription deadline. A failed network request cannot extend it. Renewal requires a fresh check. The user can unlink a device or revoke all grants in your account center. Revocation is reflected on the next check. Exhausting the traffic quota alone does not revoke eligibility or provide additional traffic.

### Integrate the two entry points

1. Review the [XBoard plugin loader](https://github.com/cedar2025/Xboard/blob/d826a3b32f73bde24acce2a3ab033c6538ce121d/app/Services/Plugin/PluginManager.php) and [account logic](https://github.com/cedar2025/Xboard/blob/d826a3b32f73bde24acce2a3ab033c6538ce121d/app/Models/User.php#L186-L200) for the reference revision. Check your fork, theme and PHP environment separately. Use an isolated staging site and a test account. Back up the test database.
2. Set `APP_URL` to your HTTPS origin, such as `https://panel.example.org`. Upload the ZIP in XBoard's plugin manager, install and enable `litsail_partner`. The migration creates a separate `litsail_partner_access` table. Uninstalling the plugin removes grants.
3. Add a same-origin page at `/litsail/authorize` in your theme. Preserve the seven authorization parameters across your normal login. Return only to this fixed page. Display the signed-in account. Do not auto-approve, embed the page in a frame, include trackers or log query strings.
4. Bundle the supplied `consent.mjs` in the theme. Replace `siteAuthenticatedPost` with the theme's authenticated JSON POST helper using the existing Sanctum bearer. Return parsed JSON and throw for non-success. Keep that credential on the provider site.
5. Add a “Revoke all Litsail access” action to the account center. Call disconnect only after confirmation. Keep the panel, plugin API, and XBoard's `client.subscribe` route on the same public HTTPS origin including any nondefault port. If downloads normally use a CDN, serve the route through a reverse proxy on the panel without redirecting the client.
6. Put `<div id="litsail-import"></div>` in the signed-in dashboard and `<div id="consent"></div>` on the authorization page. Do not pre-issue tickets, embed the dashboard, log request bodies or share handoff links. A click issues one ticket valid for 90 seconds. If the browser does not open Litsail, use the second link or return to the dashboard for a fresh ticket.

```js
import { mountPartnerImport, mountConsent } from './consent.mjs'

const button = document.getElementById('litsail-import')
if (button) mountPartnerImport(button, siteAuthenticatedPost)

if (location.pathname === '/litsail/authorize') {
  mountConsent(document.getElementById('consent'), siteAuthenticatedPost)
}

// Bind to the confirmed revoke action in the member area.
async function revokeAll() {
  await siteAuthenticatedPost('/api/v1/litsail-partner/disconnect', {})
}
```

### Interface

`GET /litsail/authorize` accepts `client_id=litsail-native`, `response_type=code`, `redirect_uri`, `scope=ads.suppress`, `state`, `code_challenge` and `code_challenge_method=S256`. The fixed callback is `https://api.gfan.io/litsail/partner/callback`. Approval returns an issuer-bound, single-use code valid for 90 seconds. The mobile client exchanges it using PKCE. All API paths below use JSON POST under `/api/v1/litsail-partner/` with no query parameters.

| Endpoint | Caller | Action |
| --- | --- | --- |
| import-ticket | Signed-in dashboard | Issue a single-use ticket on explicit consent |
| import-redeem | App | Redeem a ticket for the same account’s subscription URL and ad grant |
| approve | Signed-in website | Approve the displayed request and return the fixed redirect |
| token | App | Exchange the code and verifier for an opaque access token |
| status | App bearer | Check account status, expiry and subscription path proof |
| revoke | App bearer | Remove one grant |
| disconnect | Signed-in website | Remove every grant and outstanding code for this account |

The adapter uses XBoard's `client.subscribe` path, including its exact encoded query. Custom short links and rewritten parameters require separate verification. The plugin stores the local user ID, hashes of the capability and path, a temporary challenge and expiry. Do not log authorization headers, token responses, codes or private subscription paths. The provider sees the requests made to its own service.

## 中文接入说明

**无需登记厂商域名。** 登录厂商会员中心，点击「导入 Litsail 并授权免广告」。应用会保存完整订阅，不会自动连接。套餐有效时，连接该订阅已核验的节点即可免广告。无需登记厂商域名。面板、接口与订阅须使用相同的 HTTPS 域名和端口，不能重定向。需要 Litsail iOS 版 1.1.10 或 Android 版 1.0.21 及以上。请勿分享私人订阅链接或令牌。请先确认用户所在地区已有支持的版本，旧版无法兑换票据。

用户在厂商网站登录并同意核验订阅归属、有效状态及到期时间。仅在连接该账号已核验的节点时免广告，切换厂商、混用或断开均恢复原策略，永久 Pro 权益独立。核验结果最长有效五分钟，不能超过套餐截止时间。复核失败不延长时限，续费后需再次在线确认。流量用尽本身不取消权益，也不会增加可用流量。

1. 核对上方 XBoard 参考版本与本地分支差异，备份测试数据库，在独立测试站配置 HTTPS 的 `APP_URL`，例如 `https://panel.example.org`。
2. 在插件管理中导入 ZIP，安装并启用 `litsail_partner`。安装会创建独立授权表，卸载会删除授权记录。
3. 在主题中添加同源页面 `/litsail/authorize`。未登录时保留上方七个参数，登录后只回到该固定页面，显示当前账号。页面禁止自动授权、外站嵌入、第三方跟踪和记录查询参数。
4. 将插件中的 `consent.mjs` 加入主题，按上方示例挂载。使用站内现有 Sanctum 登录态发起 JSON POST，返回解析后的对象，失败时抛错。不要把站内登录凭据交给客户端。
5. 在账号中心加入「解除全部 Litsail 授权」，确认后请求 `disconnect`。设备端可单独解绑。厂商撤销最迟在当前核验窗口结束时生效。
6. 在已登录的会员中心放置 `<div id="litsail-import"></div>`，授权页放置 `<div id="consent"></div>`。按上方示例分别调用两个组件。点击后才签发 90 秒内有效的一次性票据。未打开时点击「再次打开 Litsail」，超时请重新导入。禁止预签发、嵌入外站或记录请求正文。下载走独立域名时，请通过面板同源反向代理直接返回 `client.subscribe` 的内容，保留路径和参数。
7. 联调应覆盖取消、同意、错误账号、过期、续费、撤销、切换同名节点和离线复核。禁止在日志中记录授权头、授权码、令牌响应或私人订阅路径。
