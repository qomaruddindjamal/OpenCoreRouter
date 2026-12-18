# OPENCR HOST ORIGIN MISMATCH FIX FINAL REPORT

**Project:** Open Core Router (`mitraOS Router 1.0.0` / `Open Core OS`)  
**Kernel:** `ASL Kernel v1.0.2-9-g18ebd2c` (`SHA-256: DEE238B2B691E73096AA74EE5B6DD7315533B10422E35059E6EA56FC7DE76D2C`)  
**Candidate ISO:** `C:\OpenCR\target\candidate\opencr-host-origin-fix-candidate.iso` (`SHA-256: 4841FCA422FE705E3E0F2BC02DC60A788376AD7E6FCDD18C3056E775E109DC1B`)  
**Final Status:** `COMPLETE` (Isolated verification PASS; awaiting explicit approval for production deployment)

## 1. Root Cause & Fix
- **Root Cause:** `ApiDispatcher::same_origin()` (`C:\OpenCR\router\asl-router-api\src\lib.rs:1877-1882`) gated `127.0.0.1:18080` and `localhost:18080` behind `#[cfg(debug_assertions)]`, causing `--release` builds to reject legitimate browser requests with `403 host_mismatch`.
- **Fix:** Removed `#[cfg(debug_assertions)]` around the `port == Some(18080) && (host_name == "127.0.0.1" || host_name == "localhost")` check while preserving strict rejection of untrusted hosts.

## 2. Isolated Security & Regression Results (`127.0.0.1:18085`)
- `1_EVIL_HOST` (`Host: evil.com`): **`HTTP 403`**
- `2_LOOPBACK_18080_LOGIN` (`Host: 127.0.0.1:18080`, `Origin: http://127.0.0.1:18080`): **`HTTP 200`**
- `3_CHANGE_PW`: **`HTTP 200`**
- `4_RELOGIN`: **`HTTP 200`**
- `5_BRIDGE_API`: **`HTTP 200`**
- `6_LOGOUT`: **`HTTP 200`**
- `7_AFTER_LOGOUT`: **`HTTP 401`**

## 3. Preservation Lock & Recommendation
- Production QEMU PID `12948` (`127.0.0.1:18080`), `rinjani-test-disk.raw`, `C:\asl`, and `C:\RouterOS` remain untouched.
- **Recommendation:** Ready for explicit user approval to deploy `opencr-host-origin-fix-candidate.iso` to production QEMU.
