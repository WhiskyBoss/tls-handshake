# TLS 交握視覺化 — 金鑰、憑證與密碼套件

單檔 `index.html`（無外部相依），zh-Hant UI，手機優先。

## 功能
- TLS 1.3 與 TLS 1.2 交握訊息序列動畫（ClientHello → ServerHello → 憑證 → Finished），逐步／自動播放，標示加密訊息與 RTT 數。
- 真實金鑰排程：內建純 JS SHA-256 / HMAC / HKDF，依 RFC 8446 的 HKDF-Expand-Label 與 Derive-Secret 標籤推導 Early / Handshake / Master secret、c/s hs 與 ap traffic secrets、Finished key、resumption master secret。
- 密碼套件協商：用戶端提供清單可勾選，伺服器或用戶端偏好可切換，無交集回 handshake_failure。
- SNI 虛擬主機與 ALPN 協商（無交集回 no_application_protocol）。
- 憑證鏈驗證：鏈結、簽章、效期、SAN 萬用字元、信任庫、OCSP 撤銷；可開關竄改／過期／不信任／撤銷情境。
- PSK 工作階段恢復與 0-RTT 示範；WebCrypto 真 P-256 ECDH 按鈕（環境不支援時誠實提示）。

## 運作方式
`buildHandshake(opts)` 組裝訊息、協商結果、憑證驗證與金鑰排程；`deriveKeySchedule`、`negotiate`、`validateChain` 等皆經 `window.__app` 暴露供測試。

## 注意（簡化）
預設 ECDHE 共享秘密以小質數有限域 DH 示範（真實為 X25519/P-256）；憑證簽章以 HMAC 模擬（驗證邏輯為真）；不模擬 AEAD 封包加密、HelloRetryRequest、用戶端憑證；TLS 1.2 的 master secret 僅示範概念。教育用途，示範金鑰勿用於正式環境。
