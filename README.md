<div align="center">

<!-- Custom animated banner -->
<a href="https://github.com/0xBassia"><img src="header.svg" width="100%" alt="Mohamed Bassia, Security Researcher"/></a>

<!-- Typing animation -->
<a href="https://github.com/0xBassia">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=800&color=58A6FF&center=true&vCenter=true&width=780&lines=Security+Researcher+%7C+Vulnerability+Hunter;Source-Code+Auditing+%26+SAST;0-day+Discovery+%26+Responsible+Disclosure;Web+Exploitation+%26+Supply-Chain+Security" alt="Typing SVG"/>
</a>

<br/>

<a href="https://github.com/advisories?query=credit%3A0xBassia"><img src="https://img.shields.io/badge/Published%20CVEs-24-58a6ff?style=for-the-badge&labelColor=0d1117"/></a>
<a href="https://github.com/0xBassia/security-research#advisories-without-a-cve"><img src="https://img.shields.io/badge/Advisories%20without%20CVE-4-388bfd?style=for-the-badge&labelColor=0d1117"/></a>
<a href="https://github.com/advisories?query=credit%3A0xBassia"><img src="https://img.shields.io/badge/Highest%20Severity-10.0%20Critical-bd00ff?style=for-the-badge&labelColor=0d1117"/></a>
<a href="https://github.com/0xBassia?tab=followers"><img src="https://img.shields.io/github/followers/0xBassia?style=for-the-badge&color=a5d6ff&labelColor=0d1117&label=Followers"/></a>

</div>

---

## `> whoami`

```bash
┌──(root㉿0xbassia)-[~]
└─# cat profile.txt

[+] Name........: Mohamed Bassia
[+] Role........: Security Researcher / Vulnerability Hunter
[+] Specialties.: Source-code auditing, 0-day discovery, web exploitation
[+] Bug classes.: Account takeover, RCE, SSRF, prototype pollution, SQLi, XSS, IDOR
[+] Credits.....: 24 published CVEs (9 via GitHub + 15 via WPScan)
[+] Advisories..: 4 further published advisories without a CVE
[+] Peak........: CVE-2026-14560, CVSS 10.0
[+] OWASP.......: Named author, OWASP Web Security Testing Guide
[+] Ecosystems..: npm, Go, Python, WordPress, Joomla
[+] Status......: Reading code others trust, finding what they missed
```

## `> CVEs --published`

<div align="center">

**24 published CVEs** &nbsp;·&nbsp; peak severity **10.0 Critical** &nbsp;·&nbsp; npm, Go, Python & WordPress &nbsp;·&nbsp; sorted by CVSS

</div>

| CVE | Target | Severity | Vulnerability Class | Published |
|:---|:---|:---|:---|:---|
| [CVE&#8209;2026&#8209;14560](https://wpscan.com/vulnerability/aba51906-91dc-4e75-ad44-373fe128deee) | `Teddy Bear Customize Addon` (<= 1.0.5) | 🟣&nbsp;Critical&nbsp;`10.0` | Unauthenticated arbitrary file upload to RCE | 2026&#8209;09&#8209;09 |
| [CVE&#8209;2026&#8209;14559](https://wpscan.com/vulnerability/90cbbed5-9662-4405-88b8-bd55854dccdf) | `Teddy Bear Customize Addon` (<= 1.0.5) | 🟣&nbsp;Critical&nbsp;`9.8` | Unauthenticated account takeover, password never verified | 2026&#8209;09&#8209;09 |
| [CVE&#8209;2026&#8209;14561](https://wpscan.com/vulnerability/4025601f-ed33-4772-b716-a9979830e10d) | `Authora - Easy Login with Mobile Number` (< 1.7.7) | 🟣&nbsp;Critical&nbsp;`9.8` | Unauthenticated account takeover via OTP disclosure | 2026&#8209;07&#8209;20 |
| [CVE&#8209;2026&#8209;14563](https://wpscan.com/vulnerability/7c7ad196-dff3-485f-9a50-8705bd796fb3) | `Advanced Customized Prompts` (<= 1.0.1) | 🟣&nbsp;Critical&nbsp;`9.8` | Unauthenticated account takeover, password never verified | 2026&#8209;09&#8209;09 |
| [CVE&#8209;2026&#8209;104971](https://github.com/makeplane/plane/security/advisories/GHSA-p57q-8hh8-7fc7) | `makeplane/plane` (<= 1.3.1) | 🔴&nbsp;High&nbsp;`8.5` | Cross-workspace IDOR plus missing authorization on asset endpoints | 2026&#8209;09&#8209;28 |
| [CVE&#8209;2026&#8209;46510](https://github.com/advisories/GHSA-m2hg-wjq3-28wq) | `form-data-objectizer` | 🔴&nbsp;High&nbsp;`8.2` | Prototype pollution via bracket-notation form keys | 2026&#8209;05&#8209;18 |
| [CVE&#8209;2026&#8209;45325](https://github.com/advisories/GHSA-cmxg-94mg-jq94) | `@tmlmobilidade/utils` | 🔴&nbsp;High&nbsp;`8.2` | Prototype pollution in `setValueAtPath` | 2026&#8209;05&#8209;18 |
| [CVE&#8209;2026&#8209;45302](https://github.com/advisories/GHSA-xp7r-j8r6-j9h3) | `parse-nested-form-data` | 🔴&nbsp;High&nbsp;`8.2` | Prototype pollution via `__proto__` in form fields | 2026&#8209;05&#8209;18 |
| [CVE&#8209;2026&#8209;46509](https://github.com/advisories/GHSA-x7q7-fchv-8h2j) | `@ranfdev/deepobj` | 🔴&nbsp;High&nbsp;`8.2` | Prototype pollution | 2026&#8209;05&#8209;14 |
| [CVE&#8209;2026&#8209;44483](https://github.com/advisories/GHSA-c567-44rc-m5hq) | `@rvf/set-get` | 🔴&nbsp;High&nbsp;`8.2` | Prototype pollution reachable via `@rvf/core` preprocessFormData | 2026&#8209;05&#8209;11 |
| [CVE&#8209;2026&#8209;12516](https://wpscan.com/vulnerability/2ac80164-03b7-4966-b022-833b4194de80) | `Fediverse Embeds` (< 1.5.8) | 🔴&nbsp;High&nbsp;`7.5` | Unauthenticated SSRF via media proxy, full read + open proxy | 2026&#8209;06&#8209;18 |
| [CVE&#8209;2026&#8209;17533](https://wpscan.com/vulnerability/13b57cdc-d954-4db6-94c2-53ad04ab0d34) | `All-in-One WP Migration and Backup` (< 7.108) | 🔴&nbsp;High&nbsp;`7.2` | Network-wide PHP code execution from a multisite subsite admin | 2026&#8209;08&#8209;14 |
| [CVE&#8209;2026&#8209;111948](https://wpscan.com/vulnerability/c47a205d-3413-4835-a852-05ea8609802a) | `Profile Builder` (< 4.0.1) | 🔴&nbsp;High&nbsp;`7.1` | Reflected XSS against administrators via unescaped page URL | 2026&#8209;10&#8209;19 |
| [CVE&#8209;2026&#8209;47378](https://github.com/advisories/GHSA-4w6r-5c2j-qf5f) | `nocodb` | 🟠&nbsp;Medium&nbsp;`6.9` | Hidden column exposure in public shared views | 2026&#8209;06&#8209;05 |
| [CVE&#8209;2026&#8209;91024](https://wpscan.com/vulnerability/a5472152-0b96-4fc6-af90-2f1b01811237) | `Booking Manager` (< 2.1.21) | 🟠&nbsp;Medium&nbsp;`6.8` | Author+ SQL injection via imported iCalendar feed UID | 2026&#8209;09&#8209;21 |
| [CVE&#8209;2026&#8209;91074](https://wpscan.com/vulnerability/e33c7673-2e31-4f0f-9e29-c65a6b4944a5) | `BSK PDF Manager` (< 3.8.2) | 🟠&nbsp;Medium&nbsp;`6.8` | Contributor+ SQL injection exposing admin password hashes | 2026&#8209;10&#8209;14 |
| [CVE&#8209;2026&#8209;14565](https://wpscan.com/vulnerability/613e5421-9da5-408a-b35d-b0def567e8db) | `Advanced Customized Prompts` (<= 1.0.1) | 🟠&nbsp;Medium&nbsp;`5.4` | Subscriber+ stored XSS via product popup configuration | 2026&#8209;09&#8209;09 |
| [CVE&#8209;2026&#8209;12517](https://wpscan.com/vulnerability/460a996f-e27d-47e8-9d68-9e6be93100c0) | `Fediverse Embeds` (< 1.5.8) | 🟠&nbsp;Medium&nbsp;`5.3` | Unauthenticated SSRF via site-info endpoint | 2026&#8209;06&#8209;18 |
| [CVE&#8209;2026&#8209;14562](https://wpscan.com/vulnerability/890f55f9-0bd0-4816-a666-a735b41ce5c7) | `Teddy Bear Customize Addon` (<= 1.0.5) | 🟠&nbsp;Medium&nbsp;`5.3` | Unauthenticated order and attachment data disclosure | 2026&#8209;09&#8209;09 |
| [CVE&#8209;2026&#8209;14566](https://wpscan.com/vulnerability/01094477-a9ad-41d9-9acd-f6ed37e6e605) | `Advanced Customized Prompts` (<= 1.0.1) | 🟠&nbsp;Medium&nbsp;`4.3` | Subscriber+ WooCommerce order metadata tampering (IDOR) | 2026&#8209;09&#8209;09 |
| [CVE&#8209;2026&#8209;105682](https://github.com/advisories/GHSA-354h-gmhv-mr9c) | `TryGhost/Ghost` (< 6.27.0) | 🟢&nbsp;Low&nbsp;`2.7` | SSRF in the webhook trigger | 2026&#8209;08&#8209;11 |
| [CVE&#8209;2026&#8209;55671](https://github.com/advisories/GHSA-29jh-8cfq-rr8x) | `zitadel/zitadel` (Go) | 🟢&nbsp;Low&nbsp;`2.3` | SSRF and denylist bypass in outgoing HTTP components | 2026&#8209;06&#8209;18 |
| [CVE&#8209;2026&#8209;9815](https://wpscan.com/vulnerability/043f449f-fc65-4218-83d2-7742e62f2af3) | `MagicForm` (<= 0.1.3) | ⚪&nbsp;Unrated | Unauthenticated arbitrary file upload to RCE | 2026&#8209;05&#8209;28 |
| [CVE&#8209;2026&#8209;9067](https://wpscan.com/vulnerability/7fac98eb-f82c-4705-a956-aba650945826) | `Schema & Structured Data for WP & AMP` (< 1.60) | ⚪&nbsp;Unrated | Unauthenticated arbitrary media upload | 2026&#8209;05&#8209;20 |

<div align="center">

<sub>🟣 Critical &nbsp;·&nbsp; 🔴 High &nbsp;·&nbsp; 🟠 Medium &nbsp;·&nbsp; 🟢 Low &nbsp;·&nbsp; ⚪ Unrated, no CVSS published by the advisory source</sub>

<sub>Scores are CVSS 3.1, except nocodb (6.9) and zitadel (2.3), which are CVSS 4.0 because that is the only version those advisories publish</sub>

<sub>9 CVEs assigned by GitHub as CNA, 8 of them indexed in the <a href="https://github.com/advisories?query=credit%3A0xBassia">GitHub Advisory Database</a> &nbsp;·&nbsp; 15 WordPress CVEs disclosed through <a href="https://wpscan.com/vulnerability/043f449f-fc65-4218-83d2-7742e62f2af3">WPScan</a></sub>

<sub>12 GitHub advisories credit me in total: the 9 above that carry a CVE, plus the 3 GitHub advisories below that never had one assigned</sub>

</div>

## `> advisories --credited`

<div align="center">

**4 published advisories** &nbsp;·&nbsp; credited as reporter, no CVE assigned

<sub>Three GitHub Security Advisories and one WPScan entry. The GitHub ones do not appear under <code>credit:0xBassia</code> because the global Advisory Database only indexes advisories that receive a CVE</sub>

</div>

| Advisory | Target | Severity | Vulnerability Class | Published |
|:---|:---|:---|:---|:---|
| [WPScan&nbsp;advisory](https://wpscan.com/vulnerability/6cdf4a3c-5200-4fbf-9d23-b067dd82fe3a) | `Advanced Posts Listing` (1.0.3 - 1.0.8) | 🟠&nbsp;Medium&nbsp;`5.3` | Unauthenticated post metadata disclosure via REST endpoint | 2026&#8209;10&#8209;22 |
| [GHSA&#8209;mrf2&#8209;rxph&#8209;r28h](https://github.com/Kunena/Kunena-Forum/security/advisories/GHSA-mrf2-rxph-r28h) | `Kunena Forum` (<= 7.0.4) | 🔴&nbsp;High&nbsp;`8.2` | Unauthenticated attachment privacy modification, missing CSRF and authorization | 2026&#8209;05&#8209;18 |
| [GHSA&#8209;wfph&#8209;gf24&#8209;pjqg](https://github.com/Kunena/Kunena-Forum/security/advisories/GHSA-wfph-gf24-pjqg) | `Kunena Forum` (<= 7.0.4) | 🟠&nbsp;Medium&nbsp;`4.3` | Missing CSRF token check on the topic rating endpoint | 2026&#8209;05&#8209;18 |
| [GHSA&#8209;px35&#8209;hwj4&#8209;wqrh](https://github.com/Kunena/Kunena-Forum/security/advisories/GHSA-px35-hwj4-wqrh) | `Kunena Forum` (<= 7.0.4) | 🟢&nbsp;Low&nbsp;`3.5` | Arbitrary-user avatar overwrite via missing CSRF check | 2026&#8209;05&#8209;18 |

## `> arsenal --list`

<div align="center">

**Source-Code Auditing & SAST**

[![CodeQL](https://img.shields.io/badge/CodeQL-2188FF?style=flat-square&logo=github&logoColor=white)](https://codeql.github.com)
[![Semgrep](https://img.shields.io/badge/Semgrep-1B2B34?style=flat-square&logo=semgrep&logoColor=58a6ff)](https://semgrep.dev)
[![CodeChecker](https://img.shields.io/badge/Static%20Analysis-58a6ff?style=flat-square&logo=sonarqube&logoColor=0d1117)](https://www.sonarsource.com)
[![Manual Review](https://img.shields.io/badge/Manual%20Code%20Review-0d1117?style=flat-square&logo=gnometerminal&logoColor=58a6ff)](https://owasp.org/www-project-code-review-guide/)

**Vulnerability Research & Exploitation**

[![Burp Suite](https://img.shields.io/badge/Burp%20Suite%20Pro-FF6633?style=flat-square&logo=burpsuite&logoColor=white)](https://portswigger.net/burp)
[![pwntools](https://img.shields.io/badge/pwntools-0d1117?style=flat-square&logo=python&logoColor=58a6ff)](https://github.com/Gallopsled/pwntools)
[![Ghidra](https://img.shields.io/badge/Ghidra-FF3B30?style=flat-square&logo=ghidra&logoColor=white)](https://ghidra-sre.org)
[![Frida](https://img.shields.io/badge/Frida-E91E63?style=flat-square&logo=frida&logoColor=white)](https://frida.re)

**Fuzzing & Supply-Chain**

[![AFL++](https://img.shields.io/badge/AFL%2B%2B-1B2B34?style=flat-square&logo=gnu&logoColor=58a6ff)](https://github.com/AFLplusplus/AFLplusplus)
[![libFuzzer](https://img.shields.io/badge/libFuzzer-262D3A?style=flat-square&logo=llvm&logoColor=58a6ff)](https://llvm.org/docs/LibFuzzer.html)
[![OSV](https://img.shields.io/badge/OSV%20Scanner-4285F4?style=flat-square&logo=google&logoColor=white)](https://github.com/google/osv-scanner)
[![Dependency Audit](https://img.shields.io/badge/Supply--Chain%20Audit-388bfd?style=flat-square&logo=npm&logoColor=white)](https://docs.npmjs.com/cli/commands/npm-audit)

**Languages**

[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)](https://go.dev)
[![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)](https://www.php.net)
[![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)](https://en.cppreference.com/w/c)
[![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)](https://www.gnu.org/software/bash/)

</div>

## `> stats --github`

<div align="center">

<a href="https://github.com/0xBassia"><img height="170" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=0xBassia&theme=tokyonight"/></a>
<a href="https://github.com/0xBassia"><img height="170" src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=0xBassia&theme=tokyonight&utcOffset=3"/></a>

<a href="https://github.com/0xBassia"><img height="170" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=0xBassia&theme=tokyonight"/></a>
<a href="https://github.com/0xBassia"><img height="170" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=0xBassia&theme=tokyonight"/></a>

</div>

## `> achievements --unlock`

<div align="center">

**Research:** &nbsp; 🛡️ 24 published CVEs &nbsp;·&nbsp; 📜 4 advisories without a CVE &nbsp;·&nbsp; 🎯 peak 10.0 Critical &nbsp;·&nbsp; 📖 <a href="https://wstg.owasp.org/latest/1-About/">OWASP WSTG author</a>

**GitHub:** &nbsp; 🦈 Pull Shark ×3 &nbsp;·&nbsp; ⚡ Quickdraw &nbsp;·&nbsp; 🤠 YOLO &nbsp;·&nbsp; 👥 Pair Extraordinaire &nbsp;·&nbsp; 🧊 Arctic Code Vault

</div>

## `> contact --secure`

<div align="center">

<a href="mailto:0xbassia@gmail.com"><img src="https://img.shields.io/badge/Email-0xbassia@gmail.com-58a6ff?style=for-the-badge&logo=gmail&logoColor=white&labelColor=0d1117"/></a>

<sub><code>root@0xbassia:~# echo "Hack the planet, responsibly."</code> <code>█</code></sub>

</div>
