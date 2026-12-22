# 蔚来签到与惊喜商城

每天 08:40 自动签到，并完成惊喜商城浏览任务。

## 文件

- `nio-checkin.stoverride`：Stash 覆写，导入后启用
- `nio-checkin.js`：脚本源码（与覆写内嵌版本一致）

## 首次使用

1. 把 `nio-checkin.stoverride` 导入 Stash 并启用。
2. 打开蔚来 App 的福利中心（签到页面），等「凭据获取成功」通知。
3. 之后每天 08:40 自动运行，成功或失败都会弹通知；凭据过期时会提醒重新打开一次 App。

## 来源与审查

改编自 ZenmoFeiShi/Qx 的 `NIO.js`（2026-12-14 加入该仓库），2026-12-22 改为 Stash API。
已审：请求只发往 `gateway-front-external.nio.com` / `app.nio.com`，登录凭据只存本机
`$persistentStore`，不发往第三方。仓库里不存放任何个人凭据。
