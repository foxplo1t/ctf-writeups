# Hellenic University Hack 2026 (UniHack)

- **Date:** December 19, 2026
- **Organiser:** Hellenic Cybersecurity Team, with Greek university teams ([event site](https://huh.ctflib.eu/))
- **Team:** IHU_Serres (International Hellenic University)
- **Result:** 9th place / 43 teams · 2792 points · 7/26 solved
- **Write-ups:** 8 challenges (6 web, 2 crypto, 1 misc/cloud)

## Write-ups

| Challenge | Category | Points | Key technique | Write-up |
|-----------|----------|--------|---------------|----------|
| Pwntheon | web | 500 | `bun:sqlite` array binding collapses the WHERE params | [web/pwntheon.md](web/pwntheon.md) |
| Beacon | web | — | JWT `alg: none` forgery | [web/beacon.md](web/beacon.md) |
| ExamLeaks | web | — | Path traversal → lodash `constructor.prototype` pollution (CVE-2019-10744) → `execFile` arg hijack | [web/examleaks.md](web/examleaks.md) |
| The Mana Vault | web | 500 | NoSQL `$ne` auth bypass + refund TOCTOU race | [web/mana-vault.md](web/mana-vault.md) |
| TeXnotes | web | 500 | Chained-regex LaTeX renderer → stored XSS → cookie theft | [web/texnotes.md](web/texnotes.md) |
| Okeanos VM | misc / cloud | 499 | SSRF to Azure IMDS via decimal-IP egress bypass | [misc/okeanos-vm.md](misc/okeanos-vm.md) |
| SLRSA | crypto | 460 | `N = (pq)²` recovered via GCD of known plaintexts, factored with `p − q` | [crypto/slrsa.md](crypto/slrsa.md) |
| Randomware | crypto | 493 | Fixed `srand(4)` seed + fully invertible custom CBC cipher | [crypto/randomware.md](crypto/randomware.md) |

**Toolchain:** Python 3, Kali Linux, curl, Burp Suite, gcc (glibc `rand()` replay).
