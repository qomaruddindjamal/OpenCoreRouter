# OPENCR HOST ORIGIN BROWSER ACCEPTANCE FINAL REPORT

**Project:** Open Core Router (`mitraOS Router 1.0.0` / `Open Core OS`)  
**Candidate ISO:** `C:\OpenCR\target\candidate\opencr-host-origin-fix-candidate.iso`  
**Candidate ISO SHA-256:** `4841FCA422FE705E3E0F2BC02DC60A788376AD7E6FCDD18C3056E775E109DC1B`  
**Final Status:** `COMPLETE` (Isolated release-mode acceptance PASS; awaiting explicit approval for production deployment)

## 1. Acceptance Results (`127.0.0.1:18085` with `Host: localhost:18080`, `Origin: http://localhost:18080`)
- `GET /login.html`: **`HTTP 200`**
- `GET /` (Dashboard): **`HTTP 200`** (`11,868` bytes)
- `POST /api/v1/auth/login` (`localhost:18080`): **`HTTP 200`**
- `POST /api/v1/auth/change-password`: **`HTTP 200`**
- `GET /api/v1/network/bridge` (authenticated): **`HTTP 200`**
- `POST /api/v1/auth/logout`: **`HTTP 200`**
- `GET /api/v1/network/bridge` (post-logout): **`HTTP 401`**
- Untrusted `Host: evil.com`: **`HTTP 403`** (verified in `OPENCR_HOST_ORIGIN_MISMATCH_FIX_FINAL_REPORT.md`)

## 2. Preservation Lock
- Production QEMU PID `12948` (`127.0.0.1:18080`), `rinjani-test-disk.raw`, `C:\asl`, and `C:\RouterOS` remain untouched.
