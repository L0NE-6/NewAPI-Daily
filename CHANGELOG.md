# Changelog

## v1.1.0 - 2026-12-18

- 签到成功后补充任务中心项（best-effort）：`GET /api/user/self` 读 `aff_quota`，有余额时 `POST /api/user/aff_transfer` 转入主额度并回读确认。
- 新增 `NEWAPI_REDEEM_KEYS` 环境变量：逐个 `POST /api/user/topup` 兑换码充值。
- 补充项失败只附注，不改变签到结论；新增离线测试。

## v1.0.0 - 2026-11-24

- Added the standalone New API daily check-in script.
- Added multi-account access-token account forms and per-account isolation.
- Added proof-of-work challenge parsing, bounded nonce solving, empty-body
  claim submission, one fresh-challenge retry after an explicit PoW refusal,
  and strict `checked_in_today`/`quota_awarded` readback.
- Added neutral already-claimed and inactive-site handling, plus explicit
  manual, authentication, malformed-response, and unconfirmed outcomes.
- Added context-aware inactive detection, email redaction, normalized host
  fingerprints, and escaped-JSON challenge handling.
- Added optional notifications, offline tests, GitHub Actions, MIT licensing,
  usage policy, third-party notices, six-language documentation, and QR assets.
