## Dilanka Kaushal Hewage (r3vpwnx)

Senior Red Team Operator and security researcher focused on vulnerability research, exploit development and coordinated disclosure. I audit real, maintained software, build working proofs of concept, and report findings to maintainers and CVE Numbering Authorities.

[r3vpwnx.space](https://r3vpwnx.space) &nbsp;|&nbsp; [LinkedIn](https://www.linkedin.com/in/r3vpwnx) &nbsp;|&nbsp; [ORCID](https://orcid.org/0009-0009-7191-468X) &nbsp;|&nbsp; dilankakaushalhewage@gmail.com

### Research

Credited with 50+ published CVEs and 38 GitHub security advisories in open-source and commercial software, covering unsafe deserialization, code injection, OS command injection, path traversal and memory-safety bugs in scientific libraries, desktop applications and native code. Advisories are published on [r3vpwnx.space](https://r3vpwnx.space) once disclosure windows close.

Current interests: native and desktop application security, web applications, Active Directory, and AI/LLM security (agents, MCP tool integrations, RAG pipelines).

**Selected CVEs and advisories**

| ID | Project | Vulnerability |
| --- | --- | --- |
| [GHSA-qvgh-w9q6-x2jc](https://github.com/nasa-jpl/mango-ingest/security/advisories/GHSA-qvgh-w9q6-x2jc) | mango-ingest&nbsp;(NASA&nbsp;Jet&nbsp;Propulsion&nbsp;Laboratory) | Unauthenticated SQL injection to remote code execution via an unvalidated version table name reaching a superuser database role |
| [GHSA-mwm3-mp5m-m3g6](https://github.com/NationalSecurityAgency/skills-service/security/advisories/GHSA-mwm3-mp5m-m3g6) | SkillTree&nbsp;/&nbsp;skills-service&nbsp;(National&nbsp;Security&nbsp;Agency) | Any signed-in user takes admin over any project, quiz or global badge through the admin-group "remove" endpoint |
| [GHSA-gj23-q73w-3hp4](https://github.com/HHS/Head-Start-TTADP/security/advisories/GHSA-gj23-q73w-3hp4) | Head&nbsp;Start&nbsp;TTADP&nbsp;(US&nbsp;HHS) | Low-privilege SQL injection giving full database read and write, plus cross-region IDOR |
| [CVE-2026-129855](https://www.cve.org/CVERecord?id=CVE-2026-129855) / [CVE-2026-129854](https://www.cve.org/CVERecord?id=CVE-2026-129854) | RedAmon | Unauthenticated root shell over the terminal WebSocket, plus cross-tenant control of agent sessions |
| [CVE-2026-154724](https://www.cve.org/CVERecord?id=CVE-2026-154724) | Agentica | AI agent sandbox escape via a nested repository's `core.fsmonitor` |
| [GHSA-g4w3-ff5h-3c7q](https://github.com/sqlfluff/sqlfluff/security/advisories/GHSA-g4w3-ff5h-3c7q) | SQLFluff | Bypass of the `--library-path none` safety control to code execution |
| [CVE-2026-149833](https://www.cve.org/CVERecord?id=CVE-2026-149833) | gptme | AI agent shell auto-approval bypass via `${_@P}` prompt expansion |
| [CVE-2026-151902](https://www.cve.org/CVERecord?id=CVE-2026-151902) | CountBot | Authentication bypass via DNS rebinding leading to RCE |
| [CVE-2026-144453](https://www.cve.org/CVERecord?id=CVE-2026-144453) | AgentCrew | SSRF and local file read via MCP schema `$ref` resolution |
| [CVE-2026-155367](https://www.cve.org/CVERecord?id=CVE-2026-155367) | EleutherAI&nbsp;lm-evaluation-harness | Code injection via the SCORE math grader |
| [GHSA-ppf5-4gw2-37j9](https://github.com/AdvancedPhotonSource/GSAS-II/security/advisories/GHSA-ppf5-4gw2-37j9) | GSAS-II&nbsp;(DOE&nbsp;/&nbsp;Argonne) | Code execution when opening a project file (.gpx) |
| [CVE-2026-120833](https://www.cve.org/CVERecord?id=CVE-2026-120833) | labbench&nbsp;(NIST) | Code execution when reading a data file (pickle auto-dispatch) |
| [CVE-2026-134704](https://www.cve.org/CVERecord?id=CVE-2026-134704) | OpenShot&nbsp;Video&nbsp;Editor | Code execution when opening a legacy project file |
| [CVE-2026-118692](https://www.cve.org/CVERecord?id=CVE-2026-118692) | CherryTree | OS command injection via the custom web link action |
| [CVE-2026-123095](https://www.cve.org/CVERecord?id=CVE-2026-123095) | mpv | Playlist entry injection via `ytdl_hook` newlines |
| [CVE-2026-120252](https://www.cve.org/CVERecord?id=CVE-2026-120252) | imagecodecs | Stack buffer overflow in the lossless JPEG decoder |
| [CVE-2026-160222](https://www.cve.org/CVERecord?id=CVE-2026-160222) | kotori&nbsp;(daq-tools) | Unauthenticated remote code execution via the HTTP export API from/to parameters passed to eval() |

Every CVE and advisory, with database links: [r3vpwnx/security-research](https://github.com/r3vpwnx/security-research#cves).

### Exploit development

Proof-of-concept exploits with root-cause analysis for publicly disclosed vulnerabilities. These CVEs were discovered by other researchers.

| CVE | Target | Vulnerability |
| --- | --- | --- |
| CVE-2026-120752 | PyMuPDF | Stack buffer overflow in callout annotation (credited analyst) |
| CVE-2026-26119 | Windows&nbsp;Admin&nbsp;Center | Improper authentication to PowerShell execution |
| CVE-2025-58434 | Flowise | Unauthenticated account takeover |
| CVE-2025-57819 | FreePBX&nbsp;Endpoint&nbsp;Manager | Unauthenticated SQL injection to RCE |
| CVE-2025-55182 | React&nbsp;/&nbsp;Next.js | RSC Flight deserialization RCE |
| CVE-2025-24367 | Cacti | Authenticated graph-template RCE |
| CVE-2025-8110 | Gogs | Symlink path traversal to arbitrary file write |
| CVE-2007-2447 | Samba | username map script command injection |

### Tools

- **RedTeam-ADLab**: automated Active Directory lab deployment
- **snmpcheck**: SNMP enumeration
- **xl2usernames**: username-list generation for assessments
- **pbkdf2-hashcat-converter**: PBKDF2 to Hashcat format conversion
- **vpn-manager**: OpenVPN manager for lab environments

### Certifications

OSCP+ · CRTL · CRTE · CRTP · CRTA · eCPTX · eCPPT · eWPT · eCRE · eJPT

---

<sub>All code and write-ups are provided for authorized security testing and education only.</sub>
