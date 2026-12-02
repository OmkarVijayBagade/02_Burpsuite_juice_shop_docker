
---

# Finding 01 — DOM-Based Cross-Site Scripting (DOM XSS)

**Application:** OWASP Juice Shop  
**Environment:** Local lab — Ubuntu Server / Kali Linux  
**Target:** http://10.0.1.135:3000  
**Tool:** Burp Suite Community, Chromium DevTools  
**Status:** Successfully reproduced  
**Challenge status:** Solved

## Objective

Demonstrate JavaScript execution through a DOM-based Cross-Site Scripting vulnerability.

## Test payload

\`\`\`html
<iframe src="javascript:alert(\`xss\`)">
\`\`\`

## Execution and observations

1. Opened the OWASP Juice Shop application.
2. Navigated to the DOM XSS challenge.
3. Submitted the challenge-provided payload through the application's input point.
4. The browser displayed a JavaScript alert.
5. Dismissed the alert.
6. Juice Shop marked the challenge as solved.

## Evidence

Screenshots are stored in:

\`evidence/dom-xss/\`

- Challenge description
- Payload submission
- JavaScript alert execution
- Score Board completion

## Security impact

The successful execution demonstrates that attacker-controlled input can result in JavaScript execution in the browser context.

Depending on the affected page, user privileges, and application context, DOM XSS may enable actions such as manipulating page content or performing actions as the victim.

This test only demonstrated JavaScript alert execution. No session theft, account compromise, or data exfiltration was tested or claimed.

## Root cause investigation

The exact DOM source, JavaScript processing path, and vulnerable sink have not yet been traced. Further source-and-sink analysis is required before documenting the underlying root cause.

## Remediation

- Avoid inserting untrusted input into the DOM using unsafe HTML sinks.
- Prefer safe DOM APIs such as \`textContent\`.
- Sanitize HTML when HTML rendering is genuinely required.
- Apply context-aware output encoding.
- Use Content Security Policy as an additional defensive layer, not as the primary fix.

## Verification

**Result:** JavaScript alert executed successfully.  
**Result:** Juice Shop Score Board marked the challenge as solved.

