# Web AppSec Labs

My write-ups of [PortSwigger Web Security Academy](https://portswigger.net/web-security) labs, solved with Burp Suite Community Edition. Each one covers what was vulnerable, how I found it, the root cause, and how I'd fix it in code.

All testing was done on PortSwigger's intentionally vulnerable lab sites.

## Progress

Labs are in the order I'm working through them. All are apprentice level. A lab is marked done only when its write-up is finished.

### SQL injection

OWASP Top 10: Injection

| # | Lab | Status | Write-up |
|---|---|---|---|
| 01 | [SQL injection vulnerability in WHERE clause allowing retrieval of hidden data](https://portswigger.net/web-security/sql-injection/lab-retrieve-hidden-data) | Done | [Write-up](labs/01-sqli-hidden-data.md) |
| 02 | [SQL injection vulnerability allowing login bypass](https://portswigger.net/web-security/sql-injection/lab-login-bypass) | To do | |

### Broken access control

OWASP Top 10: Broken Access Control

| # | Lab | Status | Write-up |
|---|---|---|---|
| 03 | [Unprotected admin functionality](https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality) | To do | |
| 04 | [Unprotected admin functionality with unpredictable URL](https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality-with-unpredictable-url) | To do | |
| 05 | [User role controlled by request parameter](https://portswigger.net/web-security/access-control/lab-user-role-controlled-by-request-parameter) | To do | |
| 06 | [User role can be modified in user profile](https://portswigger.net/web-security/access-control/lab-user-role-can-be-modified-in-user-profile) | To do | |
| 07 | [User ID controlled by request parameter](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter) | To do | |
| 08 | [User ID controlled by request parameter, with unpredictable user IDs](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-unpredictable-user-ids) | To do | |
| 09 | [User ID controlled by request parameter with data leakage in redirect](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect) | To do | |
| 10 | [User ID controlled by request parameter with password disclosure](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-password-disclosure) | To do | |
| 11 | [Insecure direct object references](https://portswigger.net/web-security/access-control/lab-insecure-direct-object-references) | To do | |

### Authentication

OWASP Top 10: Authentication Failures

| # | Lab | Status | Write-up |
|---|---|---|---|
| 12 | [Username enumeration via different responses](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-different-responses) | To do | |
| 13 | [2FA simple bypass](https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-simple-bypass) | To do | |
| 14 | [Password reset broken logic](https://portswigger.net/web-security/authentication/other-mechanisms/lab-password-reset-broken-logic) | To do | |

### Cross-site scripting (XSS)

OWASP Top 10: Injection

| # | Lab | Status | Write-up |
|---|---|---|---|
| 15 | [Reflected XSS into HTML context with nothing encoded](https://portswigger.net/web-security/cross-site-scripting/reflected/lab-html-context-nothing-encoded) | To do | |
| 16 | [Stored XSS into HTML context with nothing encoded](https://portswigger.net/web-security/cross-site-scripting/stored/lab-html-context-nothing-encoded) | To do | |
| 17 | [DOM XSS in document.write sink using source location.search](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-document-write-sink) | To do | |
| 18 | [DOM XSS in innerHTML sink using source location.search](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-innerhtml-sink) | To do | |
| 19 | [DOM XSS in jQuery anchor href attribute sink using location.search source](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-jquery-href-attribute-sink) | To do | |
| 20 | [DOM XSS in jQuery selector sink using a hashchange event](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-jquery-selector-hash-change-event) | To do | |
| 21 | [Reflected XSS into attribute with angle brackets HTML-encoded](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-attribute-angle-brackets-html-encoded) | To do | |
| 22 | [Stored XSS into anchor href attribute with double quotes HTML-encoded](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-href-attribute-double-quotes-html-encoded) | To do | |
| 23 | [Reflected XSS into a JavaScript string with angle brackets HTML encoded](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-string-angle-brackets-html-encoded) | To do | |

### Web LLM attacks

OWASP Top 10 for LLM Applications

| # | Lab | Status | Write-up |
|---|---|---|---|
| 24 | [Exploiting LLM APIs with excessive agency](https://portswigger.net/web-security/llm-attacks/lab-exploiting-llm-apis-with-excessive-agency) | To do | |
| 25 | [Exploiting AI agents to perform destructive actions](https://portswigger.net/web-security/llm-attacks/ai-powered-scanner-vulnerabilities/lab-indirect-prompt-injection-via-ai-powered-scan) | To do | |
| 26 | [Exploiting AI agents to exfiltrate sensitive information](https://portswigger.net/web-security/llm-attacks/ai-powered-scanner-vulnerabilities/lab-sensitive-information-exfiltration) | To do | |

### MCP server vulnerabilities (stretch)

Injection and Broken Access Control, in AI tool servers

| # | Lab | Status | Write-up |
|---|---|---|---|
| 27 | [SQL injection in an MCP server tool](https://portswigger.net/web-security/mcp/lab-sql-injection-in-an-mcp-tool) | To do | |
| 28 | [Broken access control in an MCP server tool](https://portswigger.net/web-security/mcp/lab-broken-access-control-in-an-mcp-tool) | To do | |
| 29 | [MCP server hides tools without restricting them](https://portswigger.net/web-security/mcp/lab-mcp-server-hides-tools-without-restricting-them) | To do | |

## Adding a write-up

1. Copy `TEMPLATE.md` to `labs/NN-short-name.md`.
2. Save the screenshot as `screenshots/NN-short-name.png`.
3. Set the status above to Done and link the write-up.
