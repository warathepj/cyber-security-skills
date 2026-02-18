# OWASP Audit Skill

A comprehensive security audit skill based on OWASP Top 10 (2023).

## Quick Start

### 1. Load the Skill
To perform an audit, simply ask:
```
Perform a security audit of this application using the owasp-audit skill
```

### 2. The Agent Will:
1.  **Identify Stack**: Detect runtime, framework, database, and auth methods.
2.  **Code Review**: Check files against the [OWASP Checklist](resources/audit_checklist.md).
3.  **Pattern Search**: Scour the codebase for [Vulnerability Patterns](resources/vulnerability_patterns.md).
4.  **Automated Checks**: Run tools like `npm audit` and custom security scripts.
5.  **Reporting**: Generate a structured report using the [Report Template](resources/report_template.md).

### 3. Review findings
The generated report will provide a prioritized list of vulnerabilities with evidence and remediation steps.

## Core Resources

- [Audit Checklist](resources/audit_checklist.md) - Point-by-point security verification.
- [OWASP Reference](resources/owasp_top_10.md) - Deep dive into each risk category.
- [Vulnerability Patterns](resources/vulnerability_patterns.md) - What code-level issues look like.
- [Remediation Examples](resources/remediation_examples.md) - Secure vs. Vulnerable code.
- [Sample Report](examples/sample_report.md) - A demonstrate of quality output.

## Automated Tools

- [Dependency Audit](scripts/dependency_audit.sh) - Cross-platform vulnerability detection.
- [Secret Scan](scripts/secret_scan.sh) - Search for hardcoded credentials.
- [Header Checker](scripts/check_headers.sh) - Verify HTTP security headers.
- [Search Patterns](scripts/search_patterns.sh) - Grep-based vulnerability discovery.
