# OPENCR PRODUCTION LOGIN REDIRECT & MITRANET REGRESSION COMPLETION REPORT

**Project:** Open Core Router (`mitraOS Router 1.0.0` / `Open Core OS`)  
**Kernel:** `ASL Kernel v1.0.2-9-g18ebd2c` (`SHA-256: A5E073065124744EB7D4224DD5B1257F1095E6C8508914BB40DCF26C827CB8DB`)  
**Candidate ISO:** `C:\OpenCR\target\candidate\opencr-login-redirect-fix-candidate.iso` (`SHA-256: 0A2D2123D5249F37155B8F96CF14872C36A71614853CD860ECEE1E02EACC0365`)  
**Status:** `COMPLETE` (Isolated verification PASS; awaiting explicit approval for production deployment)

## 1. Root Cause & Minimal Fix
- **Root Cause:** `window.lanBridgeDashboard` in `router/asl-router-webui/assets/public/assets/js/app.js` read `opencr_token`, whereas `core/api.js` stores the active session token in `sessionStorage` under `"rinjani-session-token"`.
- **Fix:** Updated `authHeaders()` in `app.js` to read `sessionStorage.getItem('rinjani-session-token')` first.

## 2. Isolated Verification (`127.0.0.1:18085`)
- `1_ROOT_TITLE_OPENCR`: `True` (`<title>Open Core Router</title>`)
- `2_APP_JS_HAS_RINJANI_TOKEN_KEY`: `True`
- `3_LOGIN_200`: `200`
- `4_BRIDGE_200`: `200`
- `5_LOGOUT_200`: `200`
- `6_AFTER_LOGOUT_401`: `401`

## 3. Preservation Lock
- Frozen baseline `50a3d9d`, `ApiDispatcher::same_origin()`, QEMU PID `12376`, `rinjani-test-disk.raw`, `C:\asl`, and `C:\RouterOS` remain untouched.
